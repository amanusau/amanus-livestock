# 08 — PLAN D'ENVIRONNEMENT LOCAL DOCKER (POSTE DE DÉVELOPPEMENT)

Ce document décrit une configuration **Docker Compose** prête à l'emploi pour le poste de développement local d'Amanus Livestock sous **Odoo 19.0 Community**, sans nécessiter de VPS ni de nom de domaine.

---

## 1. Architecture locale

- **Conteneur `db`** : `postgres:16` (encodage `UTF-8`, volume persistant `odoo-db-data`).
- **Conteneur `odoo`** : `odoo:19.0` (ou build officiel branche `19.0` avec `fonts-noto` / `fonts-dejavu` pour le rendu PDF Arabe RTL), volumes persistants `odoo-web-data` (`filestore`), montage de `odoo.conf` et des addons personnalisés `./addons`.
- **Ports exposés localement** :
  - `8069` → Interface web Odoo (`http://localhost:8069`).
  - `8072` → Longpolling / WebSocket.

---

## 2. Configuration `docker-compose.yml` de référence

```yaml
services:
  db:
    image: postgres:16
    container_name: amanus_odoo19_db
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_USER=odoo
      - POSTGRES_PASSWORD=odoo_dev_password
      - PGDATA=/var/lib/postgresql/data/pgdata
    volumes:
      - odoo-db-data:/var/lib/postgresql/data/pgdata
    restart: unless-stopped

  odoo:
    image: odoo:19.0
    container_name: amanus_odoo19_app
    depends_on:
      - db
    ports:
      - "8069:8069"
      - "8072:8072"
    environment:
      - HOST=db
      - USER=odoo
      - PASSWORD=odoo_dev_password
    volumes:
      - odoo-web-data:/var/lib/odoo
      - ./config/odoo.conf:/etc/odoo/odoo.conf:ro
      - ./addons:/mnt/extra-addons/amanus:ro
    restart: unless-stopped

volumes:
  odoo-db-data:
  odoo-web-data:
```

*(Note : pour le support PDF Arabe RTL, prévoir un `Dockerfile` léger dérivé de `FROM odoo:19.0` ajoutant `apt-get update && apt-get install -y fonts-noto-core fonts-dejavu-core` si absents de l'image de base).*

---

## 3. Fichier `config/odoo.conf` (Développement local)

```ini
[options]
addons_path = /usr/lib/python3/dist-packages/odoo/addons,/mnt/extra-addons/amanus,/mnt/extra-addons/amanus/bridges
data_dir = /var/lib/odoo
admin_passwd = admin_dev_master
db_host = db
db_port = 5432
db_user = odoo
db_password = odoo_dev_password
db_name = False
list_db = True
workers = 0
limit_time_cpu = 600
limit_time_real = 1200
log_level = info
```

*(En développement local, `list_db = True` et `workers = 0` facilitent la création de `amanus_dev_ref` / `amanus_test_ci` et le débogage).*

---

## 4. Commandes usuelles d'exploitation locale

1. **Démarrer l'environnement** :
   ```bash
   docker compose up -d
   ```
2. **Initialiser la base de référence P0 (`amanus_dev_ref`) sans données de démo** :
   ```bash
   docker compose exec odoo odoo -d amanus_dev_ref -i base,web,mail,contacts,product,stock,account,l10n_ma,purchase,sale_management,purchase_stock,sale_stock,spreadsheet_dashboard --without-demo=all --stop-after-init
   ```
3. **Consulter les logs en temps réel** :
   ```bash
   docker compose logs -f odoo
   ```
4. **Redémarrer après modification Python/XML** :
   ```bash
   docker compose restart odoo
   ```
5. **Arrêter l'environnement (tout en conservant les données dans les volumes)** :
   ```bash
   docker compose down
   ```
