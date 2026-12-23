# 06 — REVUE DES MODULES ET DÉPENDANCES CORRIGÉES

Ce document corrige la matrice des dépendances techniques des **11 modules Amanus** (et de leurs **micro-modules ponts**) sur la base des manifests réels d'**Odoo 19.0 Community**.

---

## 1. Corrections majeures apportées

1. **Retrait de `l10n_ma` du socle `amanus_livestock_core`** : `l10n_ma` dépend de `['base', 'account']`. Le laisser dans `core` forcerait l'installation comptable dès le socle technique. Il est déplacé vers le profil Finance / Déploiement Maroc.
2. **Séparation Finance P0 vs Module `amanus_livestock_finance` (P1/P2)** :
   - Les fonctions Finance **P0** (factures, paiements, revenus, charges de base) sont assurées nativement par `account` + `l10n_ma` et les ponts Achats/Ventes (`purchase_stock` et `sale_stock` tirent déjà `stock_account` et `account`).
   - Le module `amanus_livestock_finance` porte l'analytique avancée, les coûts de revient animal/lot, la répartition indirecte (**P1**) et les budgets (**P2**).
3. **Vérification de l'indépendance des modules optionnels** : aucun module optionnel (`feeding`, `health`, `reproduction`, `production`, `operations`) ne dépend d'un autre module optionnel.

---

## 2. Manifests corrigés des 11 modules principaux

| Module Amanus | `depends` Odoo 19.0 corrigés | `depends` Amanus | Rôle & Installabilité indépendante |
|---|---|---|---|
| `amanus_livestock_core` | `['base', 'mail', 'stock']` | `[]` | **Socle obligatoire**. Fermes, enclos, espèces, races, sécurité multi-fermes, audit, alertes, i18n. |
| `amanus_livestock_herd` | `['mail']` | `['amanus_livestock_core']` | **Socle cheptel P0**. Animaux, lots mixtes (`lot.line`), individualisation, mouvements, pesées, inventaires. |
| `amanus_livestock_feeding` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | **Optionnel**. Installable seul sur le cheptel. |
| `amanus_livestock_health` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | **Optionnel**. Installable seul sur le cheptel. |
| `amanus_livestock_reproduction` | `['mail']` | `['amanus_livestock_herd']` | **Optionnel**. Installable sans Production ni Santé. |
| `amanus_livestock_production` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | **Optionnel**. Installable sans Reproduction ni Santé. |
| `amanus_livestock_purchase` | `['purchase_stock', 'stock_landed_costs']` | `['amanus_livestock_herd']` | **Optionnel (V1 P0)**. Note : `purchase_stock` tire `purchase`, `stock_account` et `account`. |
| `amanus_livestock_sale` | `['sale_stock']` | `['amanus_livestock_herd']` | **Optionnel (V1 P0)**. Note : `sale_stock` tire `sale_management`/`sale`, `stock_account` et `account`. |
| `amanus_livestock_finance` | `['account', 'analytic']` | `['amanus_livestock_herd']` | **Optionnel (P1/P2)**. Installable sans `feeding`/`health`/`production` (agrège via ponts). |
| `amanus_livestock_operations` | `['hr', 'project', 'maintenance']` | `['amanus_livestock_core']` | **Optionnel (P1/P2)**. Note : `project` tire déjà `analytic`. Installable même sans `herd` si besoin. |
| `amanus_livestock_reporting` | `['spreadsheet_dashboard']` | `['amanus_livestock_core', 'amanus_livestock_herd']` | **Transversal**. Affiche dynamiquement les KPIs des seuls modules installés. |

---

## 3. Micro-modules ponts (`auto_install: True`)

Pour garantir qu'un client puisse activer n'importe quelle combinaison de modules optionnels sans dépendance forcée :

| Micro-module pont | `depends` (`auto_install: True`) | Fonctionnalité activée automatiquement |
|---|---|---|
| `amanus_livestock_sale_health` | `['amanus_livestock_sale', 'amanus_livestock_health']` | Blocages/alertes quarantaine et délais d'attente lors des ventes et livraisons. |
| `amanus_livestock_production_health` | `['amanus_livestock_production', 'amanus_livestock_health']` | Contrôle des délais d'attente sur traites laitières et productions viande. |
| `amanus_livestock_production_sale` | `['amanus_livestock_production', 'amanus_livestock_sale']` | Traçabilité aval des lots de production vendus jusqu'à l'animal/lot d'origine. |
| `amanus_livestock_finance_feeding` | `['amanus_livestock_finance', 'amanus_livestock_feeding']` | Imputation des coûts alimentaires distribués dans le coût de revient animal/lot. |
| `amanus_livestock_finance_health` | `['amanus_livestock_finance', 'amanus_livestock_health']` | Imputation des coûts médicaments et actes vétérinaires dans le coût de revient. |
| `amanus_livestock_finance_production` | `['amanus_livestock_finance', 'amanus_livestock_production']` | Calcul du coût de production unitaire (litre de lait, kg de viande, etc.). |
| `amanus_livestock_finance_operations` | `['amanus_livestock_finance', 'amanus_livestock_operations']` | Imputation analytique des coûts de maintenance et main-d'œuvre par exploitation. |

*(Aucun cycle de dépendance : tous les ponts sont des feuilles du graphe DAG.)*
