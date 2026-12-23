# 07 — MATRICE D'INSTALLATION P0 / P1 / P2 ET AUDIT DES DÉPENDANCES

Ce document sépare strictement les modules Odoo 19.0 Community à installer pour le **socle minimal P0 (V1.0)**, les **modules complémentaires P1 (V1.1)** et les **modules optionnels P2**, et vérifie la cohérence avec les 11 modules Amanus.

---

## 1. Séparation P0 / P1 / P2 des modules standards Odoo 19.0

### Liste 1 — Socle minimal P0 (V1.0)
*Seuls les modules réellement nécessaires au démarrage du développement V1.0 sont installés dans `amanus_dev_ref`.*

| Module Odoo 19.0 | Dépendances natives (`__manifest__.py` 19.0) | Rôle en V1.0 (P0) | Installation |
|---|---|---|---|
| `base`, `web` | `web` → `['base']` | Socle framework, UI OWL, multi-company, sécurité | Explicite (cœur) |
| `mail` | `['base', 'base_setup', 'bus', 'web_tour', 'html_editor']` | Chatter, activités, pièces jointes, traçabilité | Explicite |
| `contacts` | `['base', 'mail']` | Fournisseurs, clients, vétérinaires | Explicite |
| `product` | `['base', 'mail', 'uom']` | Articles (aliments, médicaments, produits, négoce animal), UoM | Explicite |
| `stock` | `['product', 'barcodes_gs1_nomenclature', 'digest']` | Entrepôts, emplacements, mouvements, lots | Explicite |
| `account` | `['base_setup', 'onboarding', 'product', 'analytic', 'portal', 'digest']` | Facturation et comptabilité générale de base (`DEC-11`) | Explicite |
| `l10n_ma` | `['base', 'account']` | Plan comptable marocain, TVA, ICE (`DEC-11`) | Explicite |
| `purchase` | `['account']` | Commandes fournisseurs, factures fournisseurs | Explicite |
| `sale_management` | `['sale', 'digest']` (`sale` → `['sales_team', 'account_payment', 'utm']`) | Devis, commandes clients, facturation ventes | Explicite |
| `purchase_stock` | `['stock_account', 'purchase']` | Réceptions stock achats (partielles/complètes) | Explicite |
| `sale_stock` | `['sale', 'stock_account']` | Livraisons stock ventes (partielles/complètes) | Explicite |
| `stock_account` | `['stock', 'account']` | Valorisation stock (tiré automatiquement par `purchase_stock` et `sale_stock`) | **Automatique** |
| `analytic` | `['base', 'mail', 'uom']` | Multi-plans analytiques (tiré automatiquement par `account`) | **Automatique** |
| `spreadsheet_dashboard` | `['spreadsheet']` (`spreadsheet` → `['bus', 'web', 'portal']`) | Tableau de bord général P0 (`RP001`) | Explicite |

### Liste 2 — Modules complémentaires P1 (à installer pour V1.1)
| Module Odoo 19.0 | Dépendances natives (19.0) | Rôle en V1.1 (P1) |
|---|---|---|
| `product_expiry` | `['stock']` | Dates d'expiration médicaments (`SA006`), aliments (`AL001`), produits (`PR010`) |
| `stock_landed_costs` | `['stock_account', 'purchase_stock']` | Frais annexes d'achat (`AC010`) |
| `hr` | `['base_setup', 'digest', 'phone_validation', 'resource_mail', 'web']` | Personnel par exploitation (`OP004`) |
| `project` | `['analytic', 'base_setup', 'mail', 'portal', 'rating', 'resource', 'web', 'web_tour', 'digest']` | Tâches quotidiennes et récurrentes (`OP005`–`OP006`) |
| `maintenance` | `['mail']` | Équipements et maintenance (`OP007`–`OP008`) |
| `calendar` *(optionnel P1)* | `['base', 'mail']` | Vue calendrier interventions/tâches |

### Liste 3 — Modules optionnels & Extensions futures P2
- `purchase_requisition` (`['purchase']`), `hr_holidays` (`['hr', 'calendar', 'resource']`), `stock_dropshipping` (`['sale_stock', 'purchase_stock']`).
- `mrp` (`['product', 'stock', 'resource']`), `mrp_account` (`['mrp', 'stock_account']`) — réservés à l'extension optionnelle P2 `amanus_livestock_feeding_mrp`.

---

## 2. Analyse des dépendances analytiques (`analytic`)

- **`analytic` est-il installé automatiquement ?** **Oui**, dès P0, car `addons/account/__manifest__.py` déclare `'analytic'` dans `depends`.
- **Fonctionnalités disponibles nativement en Odoo 19 Community** :
  - Plans analytiques multi-dimensions (`account.analytic.plan`), comptes analytiques (`account.analytic.account`), écritures analytiques (`account.analytic.line`) et champ `analytic_distribution` (répartition en % multi-plans sur lignes de factures et commandes).
- **Ce qui doit être configuré / développé par Amanus (en P1)** :
  - *Configuration* : créer les plans analytiques métier (*Exploitation*, *Espèce*, *Activité*, *Lot / Campagne*).
  - *Développement (`amanus_livestock_finance`)* : imputation automatique des sorties de stock (aliments/médicaments) vers le lot/animal, moteur de répartition des charges indirectes et calcul du coût de revient sans double comptabilisation.
- **Utilisation en P1 sans dépendance artificielle en P0** : en P0, `analytic` est présent silencieusement via `account` sans imposer de saisie analytique sur les écrans P0. L'analytique métier n'est activée dans l'interface qu'avec `amanus_livestock_finance` (P1).

---

## 3. Audit de cohérence : Plan d'installation vs Manifestes des 11 modules Amanus

La comparaison entre le socle minimal P0 ci-dessus et les manifestes prévus dans [06_MODULE_DEPENDENCIES_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/06_MODULE_DEPENDENCIES_REVIEW.md) met en évidence **2 écarts techniques à anticiper avant de coder** :

| Élément analysé | Constat / Incohérence | Conséquence et recommandation |
|---|---|---|
| **`product_expiry` dans `feeding` et `health`** | `amanus_livestock_feeding` et `amanus_livestock_health` ont un périmètre P0 + P1, mais leurs manifestes initiaux prévoyaient `depends: ['stock', 'product_expiry']`. Or `product_expiry` est classé **P1** (`SA006`, `AL001` péremption). | **Deux options sans changer le périmètre V1** : (A) retirer `product_expiry` des `depends` P0 de `feeding`/`health` et le porter via un petit module pont P1, **ou** (B) installer `product_expiry` dès le socle technique tout en n'activant les dates d'expiration sur les catégories d'articles qu'en P1. |
| **`stock_landed_costs` dans `purchase`** | `amanus_livestock_purchase` (P0) prévoyait `depends: ['purchase_stock', 'stock_landed_costs']`, alors que les frais annexes (`AC010`) sont **P1**. | Même choix : garder `amanus_livestock_purchase` sur `['purchase_stock']` en P0 et ajouter `stock_landed_costs` en V1.1 (ou via pont), ou installer `stock_landed_costs` dès la base P0 sans l'activer côté métier. |
| **`stock_account` dans `purchase` et `sale`** | `purchase_stock` et `sale_stock` dépendent directement de `stock_account` (`['stock', 'account']`). | **Cohérent** : `stock_account` et `account` sont nativement présents dès P0. |
| **Dépendances comptables indirectes** | `l10n_ma` → `account` → `analytic` ; `purchase` → `account` ; `sale` → `account_payment` → `account`. | **Cohérent** : `amanus_livestock_core` reste indépendant de `account` et `l10n_ma` (ceux-ci sont installés dans la base, sans polluer le `__manifest__.py` du socle). |
