# 06 — CHECKLIST DE PRÉPARATION ET DE VALIDATION DE L'ENVIRONNEMENT

Cette checklist permet de prononcer la conformité technique de l'environnement **Odoo 19 Community** avant tout démarrage du développement des modules Amanus Livestock.

---

## 1. Socle technique & Système

- [ ] Odoo **19.0 Community** installé depuis la branche officielle `19.0` (`LGPL-3`), sans modification du cœur.
- [ ] PostgreSQL actif en encodage `UTF-8`, rôle dédié non-superuser en production.
- [ ] `wkhtmltopdf` et polices arabes (`fonts-noto` / `fonts-dejavu`) installés et testés.
- [ ] `addons_path` configuré pour séparer `/odoo/addons` et `/amanus-livestock/addons`.
- [ ] `list_db = False` et `admin_passwd` sécurisé configurés pour Staging/Production.

## 2. Modules standards Odoo 19.0 installés

- [ ] **Catégorie A (Socle)** : `base`, `web`, `mail`, `contacts`, `product`, `stock`, `account`, `l10n_ma`, `purchase`, `sale_management`.
- [ ] **Catégorie B (Fonctionnels)** : `stock_account`, `purchase_stock`, `sale_stock`, `analytic`, `product_expiry`, `stock_landed_costs`, `spreadsheet_dashboard`, `hr`, `project`, `maintenance`.
- [ ] Aucun module Enterprise requis dans la liste des modules installés.
- [ ] Aucun module tiers non audité installé.
- [ ] `mrp` et `mrp_account` **non installés** sur le socle V1 par défaut (réservés P2).

## 3. Configurations fonctionnelles de base

- [ ] Langues `fr_FR` (défaut) et `ar_001` actives ; bascule RTL vérifiée.
- [ ] Devise `MAD` et fuseau horaire `Africa/Casablanca` configurés.
- [ ] Plan comptable `l10n_ma`, journaux et taxes configurés (TVA agricole vérifiée par expert-comptable).
- [ ] Entrepôts multi-fermes tests, UoM (`kg`, `tonne`, `litre`, `tête`), lots et dates de péremption actifs.
- [ ] Politique de facturation sur quantités reçues (achats) et livrées (ventes) activée.

## 4. Bases de données, Sauvegardes & Git

- [ ] Bases `amanus_dev_ref` (sans démo) et `amanus_test_ci` créées.
- [ ] Script de sauvegarde (`pg_dump -Fc` + `filestore`) et procédure de restauration testés avec succès.
- [ ] Dépôt Git structuré (`main`, `staging`, `develop`) sans secrets ni mots de passe versionnés.
- [ ] Tests de fumée réussis : facture `l10n_ma`, mouvement stock avec lot/péremption, impression PDF FR et AR RTL.
