# 03 — ARCHITECTURE TECHNIQUE DE L'ENVIRONNEMENT ODOO 19

Ce document définit l'infrastructure logicielle et système de référence pour héberger, développer, tester et exploiter **Amanus Livestock** sur **Odoo 19 Community** (compatible Enterprise).

---

## 1. Socle logiciel de référence

| Composant | Préconisation technique |
|---|---|
| **OS Serveur** | **Ubuntu 24.04 LTS** (ou Debian 12 Bookworm) 64-bit |
| **ERP** | **Odoo 19.0 Community** (`odoo/odoo` branche `19.0`, licence `LGPL-3`) |
| **Base de données** | **PostgreSQL 16** (ou 15/17 supporté par Odoo 19) avec encodage `UTF-8` |
| **Python** | **Python 3.10+** (natif 3.12 sous Ubuntu 24.04) dans environnement virtuel (`venv`) ou conteneur |
| **Génération PDF & RTL** | `wkhtmltopdf` (avec Qt patché) + polices arabes (`fonts-noto`, `fonts-dejavu`) |
| **Reverse Proxy & SSL** | **Nginx** + certificats **Let's Encrypt** (Certbot) — TLS 1.2/1.3, redirection HTTP → HTTPS, support WebSocket (`/websocket` sur port `8072`) |

---

## 2. Comparaison : Installation Native vs Docker

| Critère | Installation Native Linux (`systemd` + `venv`) | Conteneurisation Docker (`docker compose`) |
|---|---|---|
| **Reproductibilité** | Moyenne (dépend des paquets OS installés) | **Élevée** (image Odoo 19 + dépendances figées) |
| **Tests croisés Community / Enterprise** | Complexe (deux installations à maintenir) | **Simple** (bascule de volume/image en CI) |
| **Déploiement multi-clients (1 base/client)** | Facile sur un même serveur | Facile (1 stack partagée ou 1 conteneur par client) |
| **Débogage IDE local** | Direct et rapide (`python3 odoo-bin`) | Possible via debug distant ou montage volume |
| **Exploitation / Mises à jour** | Scripts Ansible / Bash | Rollback rapide par tag d'image |

### Recommandation
- **Poste de développement local** : **Docker Compose** (PostgreSQL + Odoo 19.0 avec `./addons` monté en volume) **ou** installation native Linux/WSL2 (`venv`) pour un débogage rapide.
- **Environnements TEST/STAGING et PRODUCTION** : **Docker Compose** (Odoo 19.0 + PostgreSQL + Nginx) pour garantir une reproductibilité stricte entre Dev, Staging et Prod, ainsi que l'exécution automatisée des tests Community / Enterprise en CI.

---

## 3. Gestion des addons et stratégie Git

### Organisation des addons (`odoo.conf`)
```ini
addons_path = /opt/odoo/odoo/addons,/opt/odoo/amanus-livestock/addons,/opt/odoo/amanus-livestock/addons/bridges
```
- **Aucune modification** du dossier standard `/opt/odoo/odoo/addons`.
- Aucun module tiers non audité (OCA ou Odoo Apps) installé sans validation préalable de sa licence (`LGPL-3`) et de sa compatibilité `19.0`.

### Stratégie de branches Git
- `main` : code validé en recette, prêt pour la production (tags de version `v1.0.0`, `v1.1.0`).
- `staging` : branche de recette fonctionnelle et tests d'intégration Community/Enterprise.
- `develop` : intégration continue des fonctionnalités en cours.
- `feature/<module>-<ticket>` : branches courtes de développement par module/fonctionnalité.

---

## 4. Dimensionnement des workers et ressources (indicatif)

| Profil de charge (par serveur/instance) | Utilisateurs simultanés | vCPU | RAM | Stockage SSD | Workers Odoo (`odoo.conf`) |
|---|---:|---:|---:|---:|---|
| **Dev / Test local** | 1 – 5 | 2 – 4 | 4 – 8 Go | 40 Go | `workers = 0` (mode debug) ou `2` |
| **PME / Exploitation unique** | 5 – 20 | 4 | 8 – 16 Go | 100 Go NVMe | `workers = 4`, `max_cron_threads = 1` |
| **Groupe multi-fermes / Multi-bases** | 20 – 60 | 8 | 32 Go | 250+ Go NVMe | `workers = 8–10`, `max_cron_threads = 2` |

*(Paramètres `limit_memory_soft`, `limit_memory_hard`, `limit_time_cpu = 600`, `limit_time_real = 1200` à calibrer selon les tests de charge de la Phase 5.)*

---

## 5. Environnements, Logs, Sauvegardes et Supervision

- **3 environnements strictement séparés** :
  1. **DEV** (local développeur) : données synthétiques, `--dev=all`.
  2. **TEST / STAGING** : copie anonymisée ou jeu de recette fixe, CI Community + Enterprise.
  3. **PRODUCTION** : HTTPS obligatoire, `list_db = False`, `admin_passwd` chiffré, sauvegardes automatisées.
- **Sauvegardes & Restauration** : dump PostgreSQL (`pg_dump -Fc`) + synchronisation `filestore` quotidiens, externalisés (stockage objet S3/off-site), test de restauration mensuel (RPO/RTO à définir avec Amanus).
- **Supervision & Logs** : rotation `logrotate` sur `/var/log/odoo/odoo-server.log`, monitoring CPU/RAM/Disque/PostgreSQL et alerte en cas d'échec de sauvegarde ou de cron.

---

## 6. Ce qui peut être préparé immédiatement sans serveur vs avec serveur

| Préparable immédiatement (sur poste local, sans serveur) | Nécessite l'acquisition du serveur (Staging / Production) |
|---|---|
| Installation locale Odoo 19.0 + PostgreSQL (Docker ou WSL2/Linux) | Provisionnement VPS/Cloud, IP fixe, nom de domaine et DNS |
| Installation des modules Catégories A & B et configuration de référence | Certificats SSL Let's Encrypt et reverse proxy Nginx en production |
| Tests `l10n_ma`, tests PDF Arabe RTL et exports de configuration | Sauvegardes externalisées off-site et supervision 24/7 |
| Initialisation du dépôt Git (`develop`/`staging`/`main`), CI et squelette `addons/` | Tests de charge multi-utilisateurs et déploiement client réel |
