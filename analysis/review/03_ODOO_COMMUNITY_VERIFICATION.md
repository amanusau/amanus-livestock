# 03 — VÉRIFICATION DES MODULES ODOO 19 COMMUNITY (BRANCHE 19.0)

Toutes les vérifications ci-dessous ont été effectuées directement sur les fichiers `__manifest__.py` du dépôt officiel `odoo/odoo` (branche **`19.0`**).

---

## 1. Tableau de vérification des modules Odoo 19.0

| Module | Édition | Présence 19.0 | Chemin exact (`odoo/odoo` 19.0) | Licence | Dépendances (`depends`) vérifiées | Fonctionnalités réellement utilisables | Conséquences pour Amanus |
|---|---|---|---|---|---|---|---|
| **`spreadsheet_dashboard`** | **Community** | Oui | `addons/spreadsheet_dashboard/__manifest__.py` | `LGPL-3` | `['spreadsheet']` | Tableaux de bord interactifs OWL intégrés, filtres globaux, pivots/listes dynamiques. | Utilisable en P0/P1 pour `amanus_livestock_reporting` sans dépendance Enterprise. |
| **`stock_landed_costs`** | **Community** | Oui | `addons/stock_landed_costs/__manifest__.py` | `LGPL-3` | `['stock_account', 'purchase_stock']` | Répartition des frais annexes (transport, assurance, manutention) sur articles stockés (quantité, poids, valeur, égal). | Utilisable pour aliments/médicaments. **Attention** : tire `stock_account` et `purchase_stock` ; ne couvre pas directement `amanus.animal`, nécessite une logique complémentaire pour imputer les frais annexes sur le cheptel. |
| **`product_expiry`** | **Community** | Oui | `addons/product_expiry/__manifest__.py` | `LGPL-3` | `['stock']` | Dates d'expiration, d'alerte, de retrait et de meilleure utilisation sur `stock.lot`. | Couvre les dates de péremption des médicaments (`SA006`), aliments (`AL001`) et produits animaux (`PR010`). |
| **`purchase_requisition`** | **Community** | Oui | `addons/purchase_requisition/__manifest__.py` | `LGPL-3` | `['purchase']` | Appels d'offres / commandes cadres fournisseurs (Blanket Orders). | Ne couvre **pas** le workflow d'approbation interne multi-critères des demandes d'achat (`AC002`). Un modèle `amanus.purchase.request` dédié est requis en P1. |
| **`hr`** | **Community** | Oui | `addons/hr/__manifest__.py` | `LGPL-3` | `['base_setup', 'digest', 'phone_validation', 'resource_mail', 'web']` | Annuaire employés, postes, départements, responsable hiérarchique, lien optionnel `res.users`. | Couvre la base RH (`OP004`, P1). À étendre avec `farm_id` et historique des affectations. |
| **`project`** | **Community** | Oui | `addons/project/__manifest__.py` | `LGPL-3` | `['analytic', 'base_setup', 'mail', 'portal', 'rating', 'resource', 'web', 'web_tour', 'digest']` | Projets, tâches, étapes, assignations, échéances, tâches récurrentes. | Couvre les tâches opérationnelles (`OP005`, `OP006`). **Note** : dépend déjà d'`analytic` nativement. |
| **`maintenance`** | **Community** | Oui | `addons/maintenance/__manifest__.py` | `LGPL-3` | `['mail']` | Équipements, catégories, demandes de maintenance préventive/corrective, périodicités. | Couvre `OP007` et `OP008` en Community ! Légère extension nécessaire pour lier à `amanus.farm` et imputer les coûts. |
| **`account`** | **Community** | Oui | `addons/account/__manifest__.py` | `LGPL-3` | `['base_setup', 'onboarding', 'product', 'analytic', 'portal', 'digest']` | Nommé *Invoicing* : factures clients/fournisseurs, avoirs, paiements, journaux, taxes, écritures comptables de base. | Couvre Finance P0 (`FI001`–`FI003`). Limites vs Enterprise (`account_accountant`) : pas de rapprochement bancaire automatisé, OCR, immobilisations ni états financiers dynamiques (`account_reports`). |
| **`analytic`** | **Community** | Oui | `addons/analytic/__manifest__.py` | `LGPL-3` | `['base', 'mail', 'uom']` | Comptabilité analytique multi-plans, comptes analytiques, distribution analytique multi-axes sur factures/lignes. | Utilisable en P1 pour structurer les axes Exploitation, Espèce, Activité, Lot. |
| **`l10n_ma`** | **Community** | Oui | `addons/l10n_ma/__manifest__.py` | `LGPL-3` | `['base', 'account']` | Plan comptable général marocain, taxes TVA, champ ICE. | **Correction audit** : ne doit **pas** être dans `depends` de `amanus_livestock_core` (car il force `account` dans le socle). À installer au niveau Finance / Déploiement Maroc. |

---

## 2. Vérification des modules ponts natifs Odoo 19.0

| Module | Édition | Chemin exact (`odoo/odoo` 19.0) | Dépendances vérifiées | Impact sur l'architecture Amanus |
|---|---|---|---|---|
| **`stock`** | Community | `addons/stock/__manifest__.py` | `['product', 'barcodes_gs1_nomenclature', 'digest']` | Socle stock matériel (entrepôts, emplacements, lots). |
| **`stock_account`** | Community | `addons/stock_account/__manifest__.py` | `['stock', 'account']` | Tiré automatiquement par `purchase_stock` et `sale_stock`. |
| **`purchase_stock`** | Community | `addons/purchase_stock/__manifest__.py` | `['stock_account', 'purchase']` | Utilisé par `amanus_livestock_purchase` (tire `stock_account` et `account`). |
| **`sale_stock`** | Community | `addons/sale_stock/__manifest__.py` | `['sale', 'stock_account']` | Utilisé par `amanus_livestock_sale` (tire `stock_account` et `account`). |

---

## 3. Modules absents de Community (Enterprise uniquement)

Les modules suivants ne figurent **pas** dans `odoo/odoo` (branche `19.0`) et relèvent d'**Odoo Enterprise** (licence propriétaire) :
- `account_accountant`, `account_reports`, `account_budget` (à noter : gestion budgétaire absente en Community standard -> module `amanus.budget` dédié en P2).
- `quality_control` (contrôle qualité -> développé en propre dans `amanus_livestock_production` en P1).
- `approvals` (circuits d'approbation -> développé dans `amanus_livestock_purchase` / `core`).
- `planning` (planning ressources Gantt -> remplacé par `project` + `calendar` en Community).
- `documents` (GED avancée -> remplacée par `ir.attachment` + Chatter).
- `stock_barcode` (interface scan mobile dédiée -> vues web responsive / QR léger en P1).

> **Conclusion sur la compatibilité** : Aucune compatibilité Enterprise n'est déclarée "validée par exécution" à ce stade (aucun code ni test exécuté). L'architecture garantit une **compatibilité structurelle par construction** en n'utilisant que des modules `LGPL-3` de la branche `19.0` listés ci-dessus. La validation effective devra être prouvée par tests automatisés en CI sur Community et Enterprise lors de la Phase 5.
