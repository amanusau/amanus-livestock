# 05 — MATRICE DES DÉPENDANCES DES MODULES

Ce document cartographie les dépendances techniques (Odoo 19 Community/Enterprise) et fonctionnelles (modules Amanus), les flux de données échangées, les possibilités d'activation indépendante et les risques associés.

---

## 1. Matrice globale des dépendances

| Module Amanus | Dépendances Odoo 19 (Community) | Dépendances Amanus obligatoires | Intégrations optionnelles (modules ponts / hooks) | Données principales échangées | Activation indépendante | Compatibilité C / E |
|---|---|---|---|---|---|---|
| **`amanus_livestock_core`** | `base`, `mail`, `stock`, `l10n_ma` | Aucune (racine) | — | Sociétés, fermes, enclos, espèces, races, utilisateurs, règles sécurité, audit, alertes | Toujours requis (socle) | 100 % C & E |
| **`amanus_livestock_herd`** | `mail`, `stock` (via core) | `amanus_livestock_core` | — | Animaux, lots, effectifs, mouvements, pesées, inventaires, mortalités, parents | Toujours requis (socle V1) | 100 % C & E |
| **`amanus_livestock_feeding`** | `stock`, `product_expiry` | `amanus_livestock_herd` | `amanus_livestock_finance` (coûts) | Rations, besoins théoriques, distributions, sorties stock aliments | **Oui** (désactivable sans bloquer le cheptel) | 100 % C & E |
| **`amanus_livestock_health`** | `stock`, `product_expiry` | `amanus_livestock_herd` | `amanus_livestock_sale` (blocages), `amanus_livestock_production` (attente lait/viande) | Interventions, vaccins, traitements, quarantaines, délais d'attente, sorties médicaments | **Oui** | 100 % C & E |
| **`amanus_livestock_reproduction`** | `mail` | `amanus_livestock_herd` | `amanus_livestock_health` (suivi véto repro) | Saillies, IA, gestations, mises bas, nouveau-nés, généalogie, sevrage | **Oui** (indépendant de Production) | 100 % C & E |
| **`amanus_livestock_production`** | `stock`, `product_expiry` | `amanus_livestock_herd` | `amanus_livestock_health` (délais d'attente), `amanus_livestock_sale` (vente produits) | Productions (lait, œufs, miel, laine, viande), contrôles qualité, lots stock produits | **Oui** (activable par type) | 100 % C & E (sans `quality_control` Enterprise) |
| **`amanus_livestock_purchase`** | `purchase_stock`, `stock_landed_costs` | `amanus_livestock_herd` | `amanus_livestock_finance` (coût acquisition) | Demandes d'achat, commandes, réceptions, création animaux/lots, frais annexes | **Oui** | 100 % C & E (sans `approvals` Enterprise) |
| **`amanus_livestock_sale`** | `sale_stock` | `amanus_livestock_herd` | `amanus_livestock_health` (restrictions sanitaires), `amanus_livestock_production` (lots produits) | Devis, commandes, ventes individuelles/lots/partielles/poids, livraisons, sorties cheptel | **Oui** | 100 % C & E |
| **`amanus_livestock_finance`** | `account`, `analytic` | `amanus_livestock_herd` | `feeding`, `health`, `production`, `purchase`, `sale`, `operations` | Plans analytiques, coûts directs/indirects, coûts de revient, budgets, marges | **Oui** (agrège les modules actifs) | 100 % C & E (sans `account_accountant` / `account_budget`) |
| **`amanus_livestock_operations`** | `hr`, `project`, `maintenance` | `amanus_livestock_core` | `amanus_livestock_herd` (tâches sur lots), `amanus_livestock_finance` (coûts) | Personnel par ferme, tâches récurrentes, équipements, maintenances | **Oui** | 100 % C & E (sans `planning` Enterprise) |
| **`amanus_livestock_reporting`** | `spreadsheet_dashboard` | `amanus_livestock_core`, `amanus_livestock_herd` | Tous les modules métier installés | KPIs consolidés, tableaux de bord profilés, rapports PDF QWeb, exports Excel | **Oui** | 100 % C & E |

---

## 2. Diagramme des dépendances

```mermaid
flowchart TD
    CORE["amanus_livestock_core<br/>(Fermes, Enclos, Espèces, Sécurité, Audit)"] --> HERD["amanus_livestock_herd<br/>(Animaux, Lots, Mouvements, Pesées)"]
    CORE --> OPS["amanus_livestock_operations<br/>(RH, Tâches, Équipements, Maintenance)"]

    HERD --> FEED["amanus_livestock_feeding<br/>(Rations, Distributions, Stocks)"]
    HERD --> HEALTH["amanus_livestock_health<br/>(Vaccins, Traitements, Quarantaine)"]
    HERD --> REPRO["amanus_livestock_reproduction<br/>(Saillies, Gestations, Naissances)"]
    HERD --> PROD["amanus_livestock_production<br/>(Lait, Viande, Qualité, Lots stock)"]
    HERD --> PURCH["amanus_livestock_purchase<br/>(Achats animaux/aliments/médicaments)"]
    HERD --> SALE["amanus_livestock_sale<br/>(Ventes individus/lots/produits)"]

    HERD --> FIN["amanus_livestock_finance<br/>(Analytique, Coût de revient, Rentabilité)"]
    FEED -.-> FIN
    HEALTH -.-> FIN
    PROD -.-> FIN
    PURCH -.-> FIN
    SALE -.-> FIN
    OPS -.-> FIN

    HEALTH -.->|Hook blocage sanitaire| SALE
    HEALTH -.->|Hook délai d'attente| PROD

    HERD --> REP["amanus_livestock_reporting<br/>(Dashboards, PDF RTL, Excel)"]
    FEED -.-> REP
    HEALTH -.-> REP
    REPRO -.-> REP
    PROD -.-> REP
    FIN -.-> REP
    OPS -.-> REP
```

*(Traits pleins : dépendance `depends` obligatoire dans `__manifest__.py` ; traits pointillés : intégration par modules ponts `auto_install: True` ou détection dynamique sans couplage fort.)*

---

## 3. Stratégie d'activation indépendante et règle de non-régression

Pour respecter la section 17.6 du cahier des charges (activation à la carte et conservation de l'historique en cas de désactivation) :

1. **Pattern "Modules Ponts" (`auto_install: True`)** :
   - Exemple : `amanus_livestock_sale` ne doit **pas** dépendre obligatoirement de `amanus_livestock_health` (sinon un client qui veut juste acheter/vendre des animaux sans module Santé serait forcé d'installer Santé).
   - À la place, un micro-module pont `amanus_livestock_sale_health` (`depends: ['amanus_livestock_sale', 'amanus_livestock_health']`, `auto_install: True`) injecte automatiquement les contrôles bloquants de quarantaine et de délai d'attente uniquement lorsque les deux modules sont installés.
   - Même principe pour `amanus_livestock_production_health` (délais d'attente lait/viande) et les connecteurs analytiques vers `amanus_livestock_finance`.

2. **Désactivation sans perte de données** :
   - Dans Odoo, désinstaller (`uninstall`) un module supprime ses modèles et données en base !
   - **Recommandation impérative** : pour « désactiver » un module fonctionnel chez un client en production sans perdre l'historique (exigence 17.6.2 : *"La désactivation d'un module ne doit pas supprimer ses données historiques"*), il faut utiliser des **drapeaux d'activation métier par entreprise** (`res.company` / `res.config.settings` + `groups_id` sur les menus et vues) plutôt que la désinstallation technique Odoo, ou archiver les enregistrements en lecture seule.

---

## 4. Risques liés aux dépendances et compatibilité Community / Enterprise

| Risque identifié | Impact | Stratégie de mitigation |
|---|---|---|
| **Dépendance accidentelle à un module Enterprise** (`account_accountant`, `quality_control`, `approvals`, `planning`, `documents`) | Le module refuserait de s'installer sur Odoo 19 Community. | Interdire formellement tout module Enterprise dans le `depends` des `__manifest__.py` Amanus. Tester chaque build en CI sur une base Odoo 19 Community vierge. |
| **Conflit de droits `ir.rule` multi-exploitations sur les modèles natifs Odoo** | Un utilisateur restreint à la Ferme A pourrait voir les commandes ou factures de la Ferme B (ou inversement être bloqué sur des écritures système). | Appliquer les `ir.rule` par ferme sur `stock.warehouse`, `stock.picking`, `purchase.order`, `sale.order` avec un groupe de contournement pour les administrateurs/direction consolidée et les tâches cron. |
| **Couplage fort vers `mrp` ou `stock_account`** | Complexifie inutilement les installations simples (éleveur individuel sans valorisation comptable de stock automatisée). | Ne pas forcer `mrp` ; garder la valorisation comptable automatique (`stock_account`) optionnelle par paramétrage. |
