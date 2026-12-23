# 04 — ARCHITECTURE DES BASES DE DONNÉES ET STRATÉGIE DE DÉPLOIEMENT

Ce document décline la décision **DEC-10 (`Q-02`)** validée par Amanus : **une base PostgreSQL dédiée par client**, tout en permettant le multi-company (`res.company`) à l'intérieur de chaque base cliente.

---

## 1. Distinction Serveur Physique vs Base PostgreSQL dédiée

- **Base dédiée ≠ serveur dédié par client** : un même serveur PostgreSQL (ou cluster) peut héberger **plusieurs bases de données isolées** (`amanus_prod_client1`, `amanus_prod_client2`, `amanus_prod_client3`), chacune associée à son propre dossier `filestore/<nom_base>/`.
- Un client très volumineux (grand groupe multi-fermes) peut être migré à tout moment vers un serveur dédié par simple `pg_dump` / `pg_restore` + copie de son `filestore`, sans aucune modification applicative.

### Configuration multi-bases sur un même serveur Odoo (`odoo.conf`)

| Paramètre | Valeur recommandée (Production) | Rôle et justification |
|---|---|---|
| `db_name` | `False` | Ne force pas une base unique au démarrage ; permet au serveur Odoo de servir plusieurs bases clients. |
| `db_user` | `odoo` | Rôle PostgreSQL propriétaire des bases (sans privilège `SUPERUSER` en production). |
| `list_db` | `False` | Masque le sélecteur de bases `/web/database/selector` pour empêcher toute énumération inter-clients. |
| `admin_passwd` | `<hash_pbkdf2_fort>` | Protège le gestionnaire de bases (généré automatiquement par Odoo au premier lancement ou via CLI). |
| `dbfilter` | `^amanus_prod_%d$` *(ou `^%h$`)* | Route automatiquement chaque sous-domaine client vers sa base PostgreSQL dédiée. |

**Exemple concret multi-clients sur un même serveur Odoo** :
- `https://atlas.amanus.ma` (`%d = atlas`) → routé automatiquement vers la base PostgreSQL **`amanus_prod_atlas`**.
- `https://souss.amanus.ma` (`%d = souss`) → routé automatiquement vers la base PostgreSQL **`amanus_prod_souss`**.
- Les deux clients partagent le même conteneur Odoo et le même serveur PostgreSQL, mais leurs données, `filestore` et sauvegardes sont **physiquement séparés**.

---

## 2. Les 4 types de bases de données à prévoir

| Base de données | Usage | Données | Durée de vie |
|---|---|---|---|
| **`amanus_dev_ref`** | Base de développement de référence | Données synthétiques (4 espèces, 2 fermes, jeux de tests) | Permanente (réinitialisable par script) |
| **`amanus_test_ci`** | Base de recette & tests automatisés | Données de recette fixes (scénarios E2E 1 à 5) | Recréée à chaque pipeline CI / recette |
| **`amanus_demo`** | Base de démonstration commerciale | Jeu de données réaliste Maroc (MAD, FR + AR) | Permanente (snapshot restaurable avant chaque démo) |
| **`amanus_prod_<client>`** | Bases clients en production | Données réelles du client (multi-sociétés possible en interne) | Permanente, sauvegardée quotidiennement |

---

## 3. Stratégie de déploiement pour les futurs clients

1. **Provisionnement** : création de la base PostgreSQL dédiée `amanus_prod_<client>` (avec `l10n_ma`, `MAD`, `fr_FR`/`ar_001`) à partir d'un gabarit propre (jamais depuis une base contenant des données de démo).
2. **Activation modulaire à la carte** : installation des modules Amanus souscrits par le client (Socle `core` + `herd` + modules optionnels activés via `res.config.settings`).
3. **Isolation des mises à jour** : les montées de version sont d'abord validées sur une copie `staging` de la base cliente avant application en production (`-u <module>`).

---

## 4. Procédure standard de sauvegarde et de restauration

### Sauvegarde automatisée (quotidienne)
1. Dump logique PostgreSQL compressé : `pg_dump -Fc -U odoo amanus_prod_<client> > backup_<client>_YYYYMMDD.dump`
2. Archive du `filestore` associé : `tar -czf filestore_<client>_YYYYMMDD.tar.gz /var/lib/odoo/filestore/amanus_prod_<client>`
3. Chiffrement et transfert vers stockage externe sécurisé ; rétention recommandée : **7 jours quotidiens + 4 semaines hebdomadaires + 6 mois mensuels**.

### Restauration contrôlée
1. Arrêt ou mise en maintenance de l'accès client.
2. Création d'une nouvelle base PostgreSQL (`createdb -O odoo amanus_restore_test`).
3. Restauration : `pg_restore -d amanus_restore_test backup_<client>_YYYYMMDD.dump` + extraction du `filestore`.
4. Vérification de cohérence (connexion, pièces jointes, dernières écritures, cheptel) avant bascule DNS/Nginx.
