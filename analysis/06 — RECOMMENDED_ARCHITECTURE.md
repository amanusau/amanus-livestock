# 06 — ARCHITECTURE FONCTIONNELLE ET TECHNIQUE RECOMMANDÉE

Ce document présente l'architecture cible d'**Amanus Livestock** sur **Odoo 19** (référence Community, compatible Enterprise), l'organisation du repository, la modélisation multi-entreprises / multi-exploitations, l'extensibilité multi-espèces et la stratégie de compatibilité.

---

## 1. Principes directeurs d'architecture

1. **Séparation stricte Cheptel biologique vs Stock matériel** :
   - Les animaux individuels (`amanus.animal`) et les lots collectifs (`amanus.herd.lot`) sont portés par des modèles dédiés Amanus (optimisés pour la zootechnie, la généalogie, les pesées et l'individualisation progressive).
   - Les aliments, médicaments et produits finis (lait, œufs, miel, laine) utilisent nativement le moteur `stock` d'Odoo 19 (`product.template`, `stock.quant`, `stock.lot`, `product_expiry`).
   - Les achats et ventes d'animaux s'appuient sur des articles génériques Odoo (ex. *Ovin engraissement*, *Bovin laitier*) servant de vecteurs commerciaux et comptables, tout en déclenchant les mouvements sur les modèles cheptel Amanus.
2. **Extensibilité par configuration (Multi-espèces)** :
   - Aucune règle métier spécifique (Ovins, Caprins, Bovins, Camelins) ne doit être codée en dur dans le socle.
   - Le modèle `amanus.species` porte les paramètres biologiques (durée de gestation min/moy/max, unités de production, catégories d'âge/sexe). L'ajout ultérieur des **Volailles**, **Apiculture**, **Lapins** ou **Équidés** se fera soit par simple paramétrage, soit par un module d'extension léger (`amanus_livestock_poultry`, etc.) héritant de `amanus_livestock_herd` / `amanus_livestock_production`.
3. **Architecture à 2 niveaux d'isolation (Entreprise + Exploitation)** :
   - Niveau 1 : `company_id` (`res.company`) — isolation étanche entre entreprises clientes (règles natives Odoo).
   - Niveau 2 : `farm_id` (`amanus.farm`) — isolation opérationnelle par ferme au sein d'une même entreprise via `allowed_farm_ids` sur `res.users` et des `ir.rule` transversales. La Direction générale dispose du groupe *Accès consolidé toutes exploitations*.
4. **Activation modulaire sans perte d'historique** :
   - Modules métier découpés par domaine avec micro-modules ponts (`auto_install: True`) pour les interactions inter-modules optionnels.
   - Drapeaux d'activation par entreprise dans `res.config.settings` pour masquer/afficher les fonctionnalités sans jamais désinstaller les tables historiques.

---

## 2. Architecture fonctionnelle en 3 couches

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                   COUCHE 3 — EXTENSIONS ESPÈCES & ACTIVITÉS                 │
│  Paramétrage Ovins / Caprins / Bovins / Camelins  |  Futurs : Volailles...  │
├─────────────────────────────────────────────────────────────────────────────┤
│                   COUCHE 2 — MODULES MÉTIER OPTIONNELS                      │
│  Alimentation | Santé | Reproduction | Production | Achats | Ventes |       │
│  Finance & Rentabilité | Opérations (RH/Tâches/Maint.) | Reporting & BI      │
│  + Micro-modules ponts (auto_install) : sale_health, production_health...   │
├─────────────────────────────────────────────────────────────────────────────┤
│                   COUCHE 1 — SOCLE COMMUN AMANUS LIVESTOCK                  │
│  amanus_livestock_core (Fermes, Enclos, Espèces, Races, Sécurité, Audit)    │
│  amanus_livestock_herd (Animaux, Lots, Individualisation, Mouvements, Pesées)│
├─────────────────────────────────────────────────────────────────────────────┤
│                   SOCLE NATIF ODOO 19 COMMUNITY (+ l10n_ma)                 │
│  base | mail | contacts | stock | product_expiry | purchase | sale |        │
│  account | analytic | hr | project | maintenance | spreadsheet_dashboard    │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Arborescence recommandée du repository

```text
amanus-livestock/
├── Documents fonctionnel/             # Cahier des charges (existant, non modifié)
├── analysis/                          # Livrables d'analyse Fit & Gap (existant)
├── addons/                            # Modules spécifiques Amanus Livestock
│   ├── amanus_livestock_core/         # Socle : fermes, enclos, espèces, sécurité, audit, alertes, i18n
│   ├── amanus_livestock_herd/         # Socle cheptel : animaux, lots, individualisation, mouvements, pesées
│   ├── amanus_livestock_feeding/      # Alimentation : rations, besoins, distributions, stocks aliments
│   ├── amanus_livestock_health/       # Santé : fiches, vaccins, traitements, quarantaine, délais d'attente
│   ├── amanus_livestock_reproduction/ # Reproduction : saillies, IA, gestations, naissances, sevrage, généalogie
│   ├── amanus_livestock_production/   # Production : lait, viande, œufs, miel, laine, qualité, stocks produits
│   ├── amanus_livestock_purchase/     # Achats : demandes/approbation, réception -> cheptel, frais annexes
│   ├── amanus_livestock_sale/         # Ventes : ventes indiv./lots/partielles/poids, livraison -> sortie cheptel
│   ├── amanus_livestock_finance/      # Finance : analytique, coût de revient, charges indirectes, budgets
│   ├── amanus_livestock_operations/   # Opérations : employés par ferme, tâches, équipements & maintenance
│   ├── amanus_livestock_reporting/    # Reporting : dashboards Spreadsheet, QWeb PDF RTL, exports Excel
│   └── bridges/                       # Micro-modules ponts (auto_install: True)
│       ├── amanus_livestock_sale_health/        # Blocages sanitaires sur ventes/livraisons
│       ├── amanus_livestock_production_health/  # Délais d'attente sur productions (lait/viande)
│       └── amanus_livestock_finance_analytic/   # Connecteurs analytiques multi-modules
├── docs/                              # Documentation technique et utilisateur
├── tests/                             # Scripts CI et tests transversaux de bout en bout
└── scripts/                           # Outils de déploiement, backup et vérification Community/Enterprise
```

---

## 4. Stratégie de compatibilité Odoo 19 Community & Enterprise

1. **Socle de dépendances 100 % Community** :
   - Aucun `__manifest__.py` ne doit référencer un module exclusivement Enterprise (`account_accountant`, `account_reports`, `quality_control`, `approvals`, `planning`, `documents`, `stock_barcode`).
2. **Respect des APIs Odoo 19 standard** :
   - Ne jamais surcharger les vues ou modèles Enterprise de manière destructive ; utiliser des héritages XML XPath robustes basés sur les vues de base (`account`, `sale`, `purchase`, `stock`).
   - En cas de présence d'Enterprise chez un client (ex. `account_accountant`), les modules Amanus s'appuient sur les mêmes modèles sous-jacents (`account.move`, `account.analytic.line`, `stock.picking`) et restent 100 % fonctionnels.
3. **Validation croisée en CI** :
   - Pipeline de tests automatisés exécuté sur une image Docker **Odoo 19 Community** (référence) et vérifié sur **Odoo 19 Enterprise** avant chaque release.

---

## 5. Sécurité, traçabilité et bilinguisme FR / AR (RTL)

- **Sécurité** :
  - 13 groupes fonctionnels mappés sur les profils du cahier des charges + séparation explicite des actions *Consulter / Créer / Modifier / Valider / Approuver / Annuler*.
  - Protection des données financières et sanitaires par groupes dédiés.
- **Traçabilité** :
  - `tracking=True` sur tous les champs critiques + `amanus.audit.log` immuable (aucun droit de suppression même pour les utilisateurs métier) avec motif obligatoire sur annulations, corrections d'inventaire et sorties de quarantaine.
- **Français / Arabe RTL** :
  - Utilisation des composants standards OWL/QWeb d'Odoo 19 sans CSS directionnel codé en dur (`margin-inline-start` / `text-align: start`).
  - Traductions `i18n/fr.po` et `i18n/ar.po` livrées et vérifiées pour chaque module.
