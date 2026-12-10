# rallly-docker-infra

Infrastructure Docker du projet « Dev avec Docker » (M2 DEVFULLSTACK) : reverse proxy **Caddy**, SSO **Authentik** (OIDC) et **Rallly** (fork avec features), le tout en Compose.

> État : stack locale en cours de mise en place. Déploiement VM Énov, CI/CD et features à venir.

## Architecture

```
navigateur ──► Caddy (seul port publié)
                 ├─ auth.localhost   ► authentik-server ─► authentik-db (Postgres)
                 │                     authentik-worker
                 ├─ rallly.localhost ► rallly ─► rallly-db (Postgres), garage (S3)
                 └─ mail.localhost   ► mailpit (SMTP de lab)
```

- Réseau `proxy` : Caddy et les services web. Caddy y porte les alias des noms d'hôte, donc Rallly joint Authentik avec la même URL que le navigateur (nécessaire à l'OIDC).
- Réseau `backend` : interne, sans accès extérieur. Bases de données et stockage ne publient aucun port.

## Démarrage local

Prérequis : Docker et Docker Compose, un utilisateur autorisé à utiliser Docker.

```bash
git clone https://github.com/nicolascarbo/rallly-docker-infra.git
cd rallly-docker-infra
cp .env.example .env
```

Remplace ensuite les valeurs factices de `.env` (voir ci-dessous), puis :

```bash
docker compose up -d
```

| Service | URL | Identifiants |
|---|---|---|
| Authentik | http://auth.localhost | `akadmin` / `AUTHENTIK_BOOTSTRAP_PASSWORD` |
| Rallly | http://rallly.localhost | via SSO (après configuration OIDC) |
| Mailpit | http://mail.localhost | aucun |

`*.localhost` est résolu en `127.0.0.1` par les navigateurs, sans toucher à `/etc/hosts`.

## Configuration du `.env`

`.env` est ignoré par Git. Seul `.env.example` (valeurs factices) est commité.

Les variables de la première section (hôtes, port, schéma) peuvent rester telles quelles en local. Les secrets sont à générer :

| Variable | Rôle | Comment la remplir |
|---|---|---|
| `AUTHENTIK_SECRET_KEY` | Clé de chiffrement d'Authentik, à ne plus changer ensuite | `openssl rand -base64 60` |
| `PG_PASS` | Mot de passe de la base d'Authentik | `openssl rand -hex 24` |
| `AUTHENTIK_BOOTSTRAP_EMAIL` | Email du compte admin `akadmin` | ton email |
| `AUTHENTIK_BOOTSTRAP_PASSWORD` | Mot de passe du compte admin | au choix |
| `SECRET_PASSWORD` | Clé de session de Rallly (32 caractères minimum) | `openssl rand -hex 24` |
| `SUPPORT_EMAIL` | Adresse de contact affichée par Rallly | au choix |
| `POSTGRES_PASSWORD` | Mot de passe de la base de Rallly | `openssl rand -hex 24` |
| `GARAGE_RPC_SECRET` | Secret interne de Garage (64 caractères hexadécimaux) | `openssl rand -hex 32` |
| `S3_ACCESS_KEY_ID` | Clé d'accès S3, format imposé : `GK` + 24 caractères hexadécimaux | `echo "GK$(openssl rand -hex 12)"` |
| `S3_SECRET_ACCESS_KEY` | Secret S3 (64 caractères hexadécimaux) | `openssl rand -hex 32` |
| `OIDC_CLIENT_ID` | Client OIDC, partagé entre le blueprint Authentik et Rallly | `openssl rand -hex 16` |
| `OIDC_CLIENT_SECRET` | Secret OIDC, partagé idem | `openssl rand -hex 32` |
| `OIDC_DISCOVERY_URL` | URL de découverte OIDC (change avec `AUTHENTIK_HOST`/schéma) | `http://auth.localhost/application/o/rallly/.well-known/openid-configuration` |

## Durcissement et scan d'images

Tous les services tournent en lecture seule (`read_only`), sans capabilities (`cap_drop: ALL`) et avec `no-new-privileges`. Exceptions minimales :

- Postgres garde `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETGID` et `SETUID`, nécessaires à son démarrage.
- Garage reste en root : ses volumes appartiennent à root.
- Authentik, Rallly, Caddy et Mailpit tournent en non-root.

Le workflow CI scanne chaque image du Compose avec Trivy (failles HIGH et CRITICAL **ayant un correctif**). Le scan est informatif : il ne bloque pas le déploiement.

| Image | Paquets système | Binaires / dépendances |
|---|---|---|
| `lukevella/rallly:4` | 15 HIGH | 29 HIGH (Node.js) |
| `ghcr.io/goauthentik/server` | 135 HIGH, 1 CRITICAL | 30 HIGH (Python) |
| `axllent/mailpit` | 29 HIGH, 2 CRITICAL | 53 HIGH, 1 CRITICAL (binaire Go) |
| `caddy` | 42 HIGH, 2 CRITICAL | 63 HIGH, 4 CRITICAL (binaire Go) |
| `postgres` 16 et 18 | 0 | 25 HIGH, 1 CRITICAL (binaire `gosu`) |
| `dxflrs/garage` | 0 | 0 |

Lecture des résultats :

- Les failles viennent des images officielles, pas de notre code : elles se corrigent en changeant de version de l'image, pas dans ce dépôt.
- Les binaires Go (Caddy, Mailpit, `gosu`) sont compilés avec une version du langage qui a des correctifs depuis.
- L'exposition est réduite : un seul port publié, bases sur un réseau interne, conteneurs en lecture seule sans capabilities, ce qui limite l'exploitation d'une faille.
- Suite possible : mettre à jour les tags des images, puis rendre le scan bloquant (`exit-code: "1"`).

## Déploiement VM Énov

Le workflow `.github/workflows/ci.yml` valide le Compose et scanne la config avec Trivy (PR et push sur `master`). Sur un push sur `master`, il déploie sur la VM via un runner GitHub self-hosted (label `enov`).

Le `.env` de production n'est jamais dans le dépôt : il vit sur la VM, dans `/opt/rallly/.env`.

Préparation de la VM :

1. Installer Docker et le plugin Compose.
2. Créer un utilisateur dédié (ex. `runner`) dans le groupe `docker` (équivaut à root sur la VM).
3. Créer `/opt/rallly/.env` avec les vrais secrets, lisible par cet utilisateur, droits `600`.
4. GitHub → Settings → Actions → Runners → New self-hosted runner (Linux), avec le label `enov`, puis `./svc.sh install && ./svc.sh start`.
5. Vérifier que la VM peut joindre `github.com` et `ghcr.io` (le filtrage sortant d'Énov n'est pas documenté).

Réglage GitHub obligatoire, car le dépôt est public : Settings → Actions → General → Fork pull request workflows → « Require approval for all outside collaborators ». Sans lui, une PR externe pourrait exécuter du code sur la VM.

Limites actuelles : le workflow déploie les images upstream, sans build ni push GHCR (à venir avec le fork de Rallly). Le scan Trivy est informatif (`exit-code: "0"`).

## Authentik (blueprints)

La config Authentik est versionnée dans `authentik/blueprints/` (montée dans `/blueprints/custom`) et appliquée au démarrage, sans clic :

- `rallly-sso.yaml` : provider + application OIDC `rallly`, groupes `rallly-admins` (superuser Authentik) et `rallly-users`, policies d'accès. Un utilisateur sans l'un de ces groupes est refusé sur Rallly.
- `rallly-invitation.yaml` : flux d'invitation externe `rallly-invitation`. L'invité remplit un formulaire et est créé dans `rallly-users`. Sans jeton valide, le flux s'arrête.

Inviter un externe : Authentik > Directory > Invitations > `demo-invite-externe` (ou en créer une), puis ouvrir `http://auth.localhost/if/flow/rallly-invitation/?itoken=<id>`.

Statut des blueprints : Authentik > Customization > Blueprints.

Comptes de démo : `demo-admin` (groupe `rallly-admins`) et `demo-user` (groupe `rallly-users`), mots de passe `DEMO_ADMIN_PASSWORD` / `DEMO_USER_PASSWORD`. Un utilisateur sans groupe est refusé sur Rallly.

Note : Rallly joint Authentik par `http://<AUTHENTIK_HOST>` (port 80 du réseau Docker), donc Caddy écoute sur 80 dans son conteneur. `HTTP_PORT` ne change que le port publié sur l'hôte.

## Reste à faire

- [x] Blueprints Authentik (SSO, groupes/policies, invitation externe) : testé en local : SSO, refus sans groupe, invitation
- [ ] Durcissement et scan d'images
- [ ] CI/CD (GitHub Actions → GHCR)
- [ ] Fork de Rallly et features (plafond de participants, expiration, liste d'attente)
- [ ] Déploiement VM Énov et écarts local/VM
