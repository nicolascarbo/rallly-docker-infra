# rallly-docker-infra

Infrastructure Docker du projet « Dev avec Docker » (M2 DEVFULLSTACK) : reverse proxy **Caddy**, SSO **Authentik** (OIDC) et **Rallly** (fork avec features), le tout en Compose.

> État : stack locale et VM Énov opérationnelles (Caddy, Authentik/SSO, Rallly, CI/CD). La VM tourne sur l'image du fork de Rallly, avec ses features.

## Architecture

```mermaid
flowchart TD
    navigateur["Navigateur"]
    subgraph proxy["Réseau proxy uniquement"]
        caddy["Caddy : seul port publié"]
    end
    subgraph commun["Réseaux proxy et backend"]
        auth["authentik-server"]
        worker["authentik-worker"]
        rallly["Rallly"]
        mailpit["Mailpit"]
    end
    subgraph backend["Réseau backend uniquement"]
        authdb["authentik-db"]
        ralldb["rallly-db"]
        garage["Garage"]
    end
    subgraph volumes["Volumes persistants"]
        v_authdb[("authentik-db")]
        v_authdata[("authentik-data")]
        v_templates[("authentik-templates")]
        v_ralldb[("rallly-db")]
        v_meta[("garage-meta")]
        v_data[("garage-data")]
    end

    navigateur -->|"HTTP : application et redirections OIDC"| caddy
    caddy -->|"HTTP : Authentik"| auth
    caddy -->|"HTTP : Rallly"| rallly
    caddy -->|"HTTP : interface mail"| mailpit
    rallly -->|"HTTP : découverte OIDC via l'adresse Authentik"| caddy
    auth -->|"PostgreSQL"| authdb
    worker -->|"PostgreSQL"| authdb
    rallly -->|"PostgreSQL"| ralldb
    rallly -->|"S3"| garage
    auth -->|"SMTP"| mailpit
    worker -->|"SMTP"| mailpit
    rallly -->|"SMTP"| mailpit
    authdb --- v_authdb
    auth --- v_authdata
    worker --- v_authdata
    auth --- v_templates
    worker --- v_templates
    ralldb --- v_ralldb
    garage --- v_meta
    garage --- v_data
```

- Le navigateur atteint Caddy, seul service publiant un port sur l'hôte ; il route les requêtes vers les interfaces Authentik, Rallly et Mailpit.
- Les groupes indiquent l'appartenance aux réseaux : `backend` est déclaré `internal: true` ; les services du groupe central sont aussi connectés à `proxy`.
- Pour les échanges OIDC concernés, Rallly utilise l'adresse d'Authentik via Caddy, comme le navigateur lors de ses redirections.
- Les volumes conservent les données persistantes ; les traits sans flèche indiquent leurs montages, pas des flux réseau.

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

Limites actuelles : au merge sur `master`, la CI construit le fork (`hlaclau/rallly-school-fork`, branche `main`), pousse l'image sur `ghcr.io/<owner>/rallly-school-fork` (`latest` + SHA), puis déploie. Les scans Trivy (config et images) sont informatifs (`exit-code: "0"`).

## Écarts local / VM

Le même `docker-compose.yml` et les mêmes images sont utilisés partout. Seuls l'environnement et le mode de lancement changent :

| | Local | VM Énov (`10.2.192.5`) |
|---|---|---|
| Noms d'hôte | `*.localhost` | `*.10.2.192.5.nip.io` (résolu vers l'IP de la VM) |
| Accès | `127.0.0.1:80` | `10.2.192.5:80`, via le VPN NetBird |
| Fichier `.env` | `./.env`, copié de `.env.example` | `/opt/rallly/.env`, secrets générés sur la VM |
| Lancement | `docker compose up -d` à la main | automatique par la CI à chaque push sur `master` |
| Système | Docker du poste | Rocky Linux 9, SELinux en mode Enforcing |
| TLS | non (HTTP) | non (HTTP) |

Pièges rencontrés :

- Caddy doit écouter sur le port 80 dans son conteneur : Rallly joint Authentik par l'alias réseau, sur ce port.
- Un provider OIDC créé par script n'a aucun `grant_types` : Authentik refuse alors la connexion. Les blueprints les déclarent.
- La VM n'avait pas de `/etc/resolv.conf` : DNS configuré via NetworkManager.
- SELinux empêche systemd de lancer le runner depuis le home : ses exécutables ont l'étiquette `bin_t`.

## Sécurité : choix et limites

En place :

- Un seul port publié (Caddy). Bases de données et stockage sont sur le réseau `backend`, interne et sans accès extérieur.
- `read_only`, `cap_drop: ALL` et `no-new-privileges` sur tous les services (détail dans « Durcissement et scan d'images »).
- Secrets hors dépôt (`.env` ignoré), variables obligatoires sans valeur par défaut, images à version épinglée (sauf Rallly : image du fork, tag `latest` sur GHCR).
- Accès à Rallly limité aux groupes `rallly-admins` et `rallly-users` d'Authentik.
- Dépôt public : les workflows des PR externes exigent une approbation, car le runner exécute du code sur la VM.

Limites assumées :

- HTTP sans TLS : les échanges (dont les mots de passe) ne sont pas chiffrés, la VM n'est joignable que via le VPN.
- Le runner appartient au groupe `docker`, équivalent à root sur la VM.
- Connexion SSH en `root` sur la VM.
- Garage tourne en root et Postgres garde quelques capabilities, nécessaires à leur démarrage.
- Les failles des images officielles ne sont pas corrigées : le scan est informatif, il ne bloque pas le déploiement.

## Authentik (blueprints)

La config Authentik est versionnée dans `authentik/blueprints/` (montée dans `/blueprints/custom`) et appliquée au démarrage, sans clic :

- `rallly-sso.yaml` : provider + application OIDC `rallly`, groupes `rallly-admins` (superuser Authentik) et `rallly-users`, policies d'accès. Un utilisateur sans l'un de ces groupes est refusé sur Rallly.
- `rallly-invitation.yaml` : flux d'invitation externe `rallly-invitation`. L'invité remplit un formulaire et est créé dans `rallly-users`. Sans jeton valide, le flux s'arrête.

Inviter un externe : Authentik > Directory > Invitations > `demo-invite-externe` (ou en créer une), puis ouvrir `http://auth.localhost/if/flow/rallly-invitation/?itoken=<id>`. Sur la VM : `http://auth.10.2.192.5.nip.io/if/flow/rallly-invitation/?itoken=<id>`.

Statut des blueprints : Authentik > Customization > Blueprints.

Comptes de démo : `demo-admin` (groupe `rallly-admins`) et `demo-user` (groupe `rallly-users`), mots de passe `DEMO_ADMIN_PASSWORD` / `DEMO_USER_PASSWORD`. Un utilisateur sans groupe est refusé sur Rallly.

Note : Rallly joint Authentik par `http://<AUTHENTIK_HOST>` (port 80 du réseau Docker), donc Caddy écoute sur 80 dans son conteneur. `HTTP_PORT` ne change que le port publié sur l'hôte.

## Fork de Rallly

Le code applicatif est dans le fork [`hlaclau/rallly-school-fork`](https://github.com/hlaclau/rallly-school-fork) (branche `main`), pas dans ce dépôt. La CI en construit l'image (`apps/web/Dockerfile`), la publie sur `ghcr.io/<owner>/rallly-school-fork` et la VM la déploie : c'est la valeur par défaut de `RALLLY_IMAGE` dans le Compose.

## Features

Deux features du catalogue du sujet et une feature libre, développées dans le fork. Les deux features du catalogue sont testées sur la VM. Les tests unitaires de la règle de places sont dans `apps/web/src/features/poll/participant/mutations.test.ts`, côté fork.

### Plafond de participants par créneau (n°3, issues Rallly #155 et #204)

**Problème.** Rallly n'a aucune limite : tout le monde peut répondre « oui » sur un même créneau.

**Règle.** Le paramètre **« Participant limit per option »** (de 1 à 10 000) fixe le nombre de « oui » par créneau. Seul « oui » prend une place : « si nécessaire » et « non » n'en prennent pas. La règle est vérifiée **côté serveur**, sous verrou : deux réponses simultanées ne peuvent pas prendre la dernière place. Un participant qui modifie sa propre réponse garde sa place.

**Résultat.** Au-delà du plafond, le vote est refusé avec un message explicite.

| Paramètre dans la création du sondage | Vote refusé sur un créneau plein |
|---|---|
| ![Paramètre du plafond](docs/images/plafond-parametre.png) | ![Vote refusé](docs/images/plafond-refus.png) |

### Expiration automatique du sondage (n°4, issues Rallly #134 et #441)

**Problème.** Un sondage reste ouvert tant que l'organisateur ne le ferme pas à la main.

**Règle.** Le paramètre **« Expiry »** fixe une date et une heure, obligatoirement dans le futur à la création. À cette échéance, le sondage se ferme tout seul (tâche automatique). Les écritures sont refusées dès l'échéance, sans attendre le passage de cette tâche : le serveur contrôle lui-même la date.

**Résultat.** Après l'échéance, plus aucune réponse n'est acceptée.

| Paramètre dans la création du sondage | Vote refusé après l'échéance |
|---|---|
| ![Paramètre d'expiration](docs/images/expiration-parametre.png) | ![Vote refusé après l'échéance](docs/images/expiration-refus.png) |

### Liste d'attente par créneau (feature libre)

**Problème.** Quand un créneau est plein, un participant qui voulait y répondre « oui » est simplement refusé. Si quelqu'un se désiste ensuite, la place reste vide et personne n'est prévenu.

**Règle.** Un participant peut rejoindre ou quitter la liste d'attente d'un créneau complet. Quand une place se libère, le premier de la liste reçoit automatiquement un « oui », tant que le sondage accepte encore les votes. Si le plafond est augmenté ou supprimé, les places disponibles sont attribuées dans l'ordre d'arrivée. Les attributions se font sous le verrou du sondage : le plafond reste respecté même avec des réponses simultanées.

**Périmètre.** Aucun e-mail n'est envoyé : les autres navigateurs doivent recharger la page pour voir une promotion. La feature repose sur le plafond de participants et sur une migration de base de données (`20261211120000_add_slot_waitlist`), appliquée au démarrage de Rallly. Ses tests d'intégration (ordre d'arrivée, concurrence, expiration) sont dans le fork.

## Reste à faire

- [x] Blueprints Authentik (SSO, groupes/policies, invitation externe) : testé en local : SSO, refus sans groupe, invitation
- [x] CI/CD : validation, scan de la config, déploiement automatique sur la VM
- [x] Déploiement VM Énov et écarts local/VM
- [x] Durcissement et scan d'images
- [x] Build et publication des images (GHCR)
- [x] Fork de Rallly et features du catalogue (plafond de participants, expiration automatique)
- [x] Feature libre : liste d'attente (développée dans le fork)
