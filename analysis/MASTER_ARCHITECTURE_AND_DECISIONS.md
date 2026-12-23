# DOCUMENT MAÎTRE — ARCHITECTURE ET DÉCISIONS AMANUS LIVESTOCK

**Statut du document** : Référentiel maître de consolidation (préalable à la Phase 2 — Conception détaillée)  
**Base fonctionnelle** : [CAHIER DES CHARGES FONCTIONNEL.docx](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx) (v1.0, 187 pages)  
**Sources consolidées** : Ensemble des 10 documents de `analysis/` et des 13 documents d'audit de `analysis/review/`

> **Règle de gouvernance** : Ce document distingue strictement les décisions **CONFIRMÉES** (exigences explicites du cahier des charges ou faits techniques vérifiés sur `odoo/odoo` branche `19.0`), les options **RECOMMANDÉES — validation Amanus nécessaire**, et les points **EN ATTENTE DE DÉCISION**. Aucune recommandation ne doit être considérée comme validée sans accord explicite d'Amanus.

---

## 1. Registre consolidé des décisions

| ID | Décision / Orientation | Statut | Source(s) |
|---|---|---|---|
| **DEC-01** | **Socle Odoo 19 Community (LGPL-3)** avec compatibilité structurelle Odoo 19 Enterprise (aucune dépendance Enterprise dans `__manifest__.py`). | **CONFIRMÉE** (CDC § 2.6, § 21.4) | CDC, [03_ODOO_COMMUNITY_VERIFICATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/03_ODOO_COMMUNITY_VERIFICATION.md) |
| **DEC-02** | **Séparation Cheptel biologique vs Stock matériel** : modèles dédiés `amanus.animal` / `amanus.herd.lot` pour les animaux ; `stock` natif Odoo pour aliments, médicaments et produits finis. | **RECOMMANDÉE — validation Amanus nécessaire** | [01 — GENERAL_ANALYSIS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/01%20%E2%80%94%20GENERAL_ANALYSIS.md), [06 — RECOMMENDED_ARCHITECTURE.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/06%20%E2%80%94%20RECOMMENDED_ARCHITECTURE.md) |
| **DEC-03** | **Lots mixtes multi-espèces retenus** via `amanus.herd.lot` + `amanus.herd.lot.line` (suivi séparé des effectifs, pesées, rations, traitements et coûts par espèce). | **CONFIRMÉE** (CDC § 3.3 & validation Amanus) | CDC § 3.3, [04_ARCHITECTURE_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/04_ARCHITECTURE_REVIEW.md) |
| **DEC-04** | **Architecture en 11 modules principaux + 7 micro-modules ponts (`auto_install: True`)** pour garantir l'activation indépendante des modules optionnels sans cycle. | **RECOMMANDÉE — validation Amanus nécessaire** | [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md), [06_MODULE_DEPENDENCIES_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/06_MODULE_DEPENDENCIES_REVIEW.md) |
| **DEC-05** | **Retrait de `l10n_ma` de `amanus_livestock_core`** : `l10n_ma` tirant `account`, il est positionné au niveau Finance / Déploiement Maroc plutôt que dans le socle technique. | **RECOMMANDÉE — validation Amanus nécessaire** | [01_ANALYSIS_AUDIT.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/01_ANALYSIS_AUDIT.md) (`AUD-01`), [06_MODULE_DEPENDENCIES_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/06_MODULE_DEPENDENCIES_REVIEW.md) |
| **DEC-06** | **Désactivation métier par drapeaux (`res.config.settings`)** plutôt que désinstallation technique Odoo, afin de préserver les données historiques. | **RECOMMANDÉE — validation Amanus nécessaire** (répond à CDC § 17.6.2) | CDC § 17.6.2, [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) |
| **DEC-07** | **Architecture financière à 3 couches** (Comptabilité générale Odoo P0 / Analytique Odoo P1 / Moteur de coût de revient Amanus P1-P2) avec source de vérité unique sans double comptabilisation. | **RECOMMANDÉE — validation Amanus nécessaire** | [05_FINANCIAL_MODEL_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/05_FINANCIAL_MODEL_REVIEW.md) |
| **DEC-08** | **Séparation stricte `mrp.bom` (recette de fabrication) vs `amanus.ration` (régime animal)** et intégration `mrp` via module pont optionnel `amanus_livestock_feeding_mrp` en **P2**. | **RECOMMANDÉE — validation Amanus nécessaire** | [11_MRP_MANUFACTURING_INTEGRATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/11_MRP_MANUFACTURING_INTEGRATION.md), [12_NUTRITION_FORMULATION_AND_TRACEABILITY.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/12_NUTRITION_FORMULATION_AND_TRACEABILITY.md) |
| **DEC-09** | **Traçabilité multi-lots via `stock.move` / `stock.move.line`** sur `amanus.feed.distribution.line` (sans `Many2one lot_id` unique), gérant multi-lots, distributions partielles et retours. | **RECOMMANDÉE — validation Amanus nécessaire** | [13_TRACEABILITY_AND_NUTRITION_TECHNICAL_VALIDATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/13_TRACEABILITY_AND_NUTRITION_TECHNICAL_VALIDATION.md) |
| **DEC-10** | **Topologie de déploiement** : 1 base PostgreSQL dédiée par client, avec multi-company natif (`res.company`) possible à l'intérieur de chaque base. | **CONFIRMÉE** (`Q-02` validée Amanus) | [04_ARCHITECTURE_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/04_ARCHITECTURE_REVIEW.md), [09_FINAL_OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/09_FINAL_OPEN_QUESTIONS.md) |
| **DEC-11** | **Comptabilité générale & valorisation du cheptel** : socle Odoo 19 Community avec `account` et `l10n_ma` (Enterprise non obligatoire) ; suivi analytique du cheptel en V1, sans génération automatique d'écritures d'actifs biologiques. | **CONFIRMÉE** (`Q-03`, `Q-04` validées Amanus) | [05_FINANCIAL_MODEL_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/05_FINANCIAL_MODEL_REVIEW.md), [09_FINAL_OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/09_FINAL_OPEN_QUESTIONS.md) |
| **DEC-12** | **Vente au poids réel (`VE007`)** maintenue en **P0 / V1.0**. | **CONFIRMÉE** (`Q-05` validée Amanus) | [07_P0_P1_P2_FINAL_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/07_P0_P1_P2_FINAL_MATRIX.md), [09_FINAL_OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/09_FINAL_OPEN_QUESTIONS.md) |
| **DEC-13** | **Interface Arabe et support RTL complet (`AD005`)** : confirmation du palier V1.1 (P1) vs V1.0 (P0) (`Q-10`). | **EN ATTENTE DE DÉCISION** | [07_P0_P1_P2_FINAL_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/07_P0_P1_P2_FINAL_MATRIX.md), [09_FINAL_OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/09_FINAL_OPEN_QUESTIONS.md) |

---

## 2. Périmètre produit et priorisation (V1, P0, P1, P2, Exclusions)

La matrice Fit & Gap complète ([03 — FIT_GAP_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/03%20%E2%80%94%20FIT_GAP_MATRIX.md)) couvre **115 exigences** : **14 `FIT`** (12,2 %), **11 `CONFIG`** (9,6 %), **24 `ADAPT`** (20,9 %), **65 `DEV`** (56,5 %), **0 `THIRD`**, **0 `GAP`**, **1 `STUDY`** (`FI004`).

### 2.1. Périmètre V1 (2 paliers : V1.0 P0 + V1.1 P1)
- **V1.0 (P0 — Socle opérationnel indispensable)** :
  - **Socle & Admin** : multi-entreprises (`res.company`), multi-exploitations (`amanus.farm`), sites/enclos de base, espèces/races (Ovins, Caprins, Bovins, Camelins), 13 profils utilisateurs, isolation données, documents (Chatter), audit opérations sensibles, interface **FR**.
  - **Cheptel** : fiches individuelles, lots mixtes (`lot.line`), identification interne/officielle, entrées/sorties, mouvements, individualisation progressive, statuts, pesées, historique, inventaire physique, mortalité.
  - **Alimentation P0** : catalogue aliments, stocks, UoM, rations, affectation lots, besoins théoriques, distributions & sorties de stock.
  - **Santé P0** : fiches sanitaires (individu/lot), interventions, traitements, vaccinations, historique, mortalités.
  - **Achats & Ventes P0** : fournisseurs/clients, devis, commandes, réceptions partielles, entrée cheptel à réception, vente individuelle/lot/partielle, sortie cheptel à livraison, facturation, **vente au poids réel (`VE007` — confirmée P0)**.
  - **Finance & Reporting P0** : intégration comptable Odoo (`account` + `l10n_ma`), revenus/charges/factures/règlements, tableau de bord général (effectifs, stocks, achats/ventes).
- **V1.1 (P1 — V1 étendue)** :
  - **Reproduction** : reproducteurs, saillies, IA, gestations, mises bas, nouveau-nés, mort-nés, sevrage, généalogie visuelle, indicateurs de base.
  - **Production animale** : types configurables (lait, viande, œufs, miel, laine), traite laitière, intégration stock, traçabilité lots, **contrôle qualité Community**, pertes de production.
  - **Santé & Alimentation P1** : stocks médicaments & péremptions (`product_expiry`), **quarantaines**, **délais d'attente**, **blocages sanitaires sur ventes/productions**, rappels, coûts alimentaires/sanitaires, pertes alimentaires, alertes rupture prévisionnelles.
  - **Achats & Ventes P1** : demandes d'achat & workflow d'approbation Community, frais annexes (`stock_landed_costs` + cheptel), écarts, acomptes, vente des produits issus de la production, tarifs spécifiques clients.
  - **Finance P1** : axes analytiques (`analytic`), coût d'acquisition, coût de revient animal/lot, répartition charges indirectes, rentabilité par ferme/lot.
  - **Opérations P1** : capacités bâtiments & alertes, personnel par ferme (`hr`), tâches & récurrences (`project`), équipements (`maintenance`).
  - **Reporting & Admin P1** : tableaux de bord spécialisés, centre de notifications (`amanus.alert`), rapports PDF QWeb, exports Excel, interface **Arabe & RTL complet**.

### 2.2. Évolutions P2
- Gestion budgétaire (`amanus.budget`), comparaisons multi-campagnes et multi-exploitations normalisées.
- Campagnes de reproduction comparatives, analyses avancées de performance pondérale, sanitaire, qualité et coûts de production détaillés.
- Maintenance préventive/corrective avancée.
- Extensions futures d'espèces (Volailles, Apiculture, Lapins, Équidés).
- **Extension optionnelle Fabrication & Nutrition** (`amanus_livestock_feeding_mrp`, issue des docs 11–13).

### 2.3. Périmètre explicitement exclu (CDC § 1.8 & § 22.5)
Cultures agricoles, pâturages et transhumance, points d'eau, abattoirs industriels, transformation agroalimentaire avancée, paie et déclarations sociales complètes, IA prédictive, intégration garantie avec les systèmes ONSSA, fonctionnement hors ligne complet.

### 2.4. Hypothèses de conception
- Référence technique : **Odoo 19 Community** (modules `LGPL-3` vérifiés dans `odoo/odoo` branche `19.0`).
- Aucune dépendance bloquante à des modules tiers non audités ou à des modules Enterprise.
- Conservation des données historiques lors de la désactivation fonctionnelle d'un module optionnel.

---

## 3. Architecture des modules et dépendances

### 3.1. Les 11 modules principaux (vérifiés sur `odoo/odoo` 19.0)

| Module Amanus | `depends` Odoo 19.0 | `depends` Amanus | Catégorie |
|---|---|---|---|
| `amanus_livestock_core` | `['base', 'mail', 'stock']` | `[]` | Socle P0 |
| `amanus_livestock_herd` | `['mail']` | `['amanus_livestock_core']` | Socle P0 |
| `amanus_livestock_feeding` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | Optionnel P0/P1 |
| `amanus_livestock_health` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | Optionnel P0/P1 |
| `amanus_livestock_reproduction` | `['mail']` | `['amanus_livestock_herd']` | Optionnel P1/P2 |
| `amanus_livestock_production` | `['stock', 'product_expiry']` | `['amanus_livestock_herd']` | Optionnel P1/P2 |
| `amanus_livestock_purchase` | `['purchase_stock', 'stock_landed_costs']` *(tire `purchase`, `stock_account`, `account`)* | `['amanus_livestock_herd']` | Optionnel V1 P0/P1 |
| `amanus_livestock_sale` | `['sale_stock']` *(tire `sale`, `stock_account`, `account`)* | `['amanus_livestock_herd']` | Optionnel V1 P0/P1 |
| `amanus_livestock_finance` | `['account', 'analytic']` | `['amanus_livestock_herd']` | Optionnel P1/P2 |
| `amanus_livestock_operations` | `['hr', 'project', 'maintenance']` *(tire `analytic`)* | `['amanus_livestock_core']` | Optionnel P1/P2 |
| `amanus_livestock_reporting` | `['spreadsheet_dashboard']` *(tire `spreadsheet`)* | `['amanus_livestock_core', 'amanus_livestock_herd']` | Transversal P0/P1/P2 |

### 3.2. Micro-modules ponts (`auto_install: True`) & Extension optionnelle MRP (`P2`)
- **7 ponts `auto_install: True`** (feuilles du DAG, activés uniquement si les deux modules parents sont installés) :
  - `amanus_livestock_sale_health`, `amanus_livestock_production_health`, `amanus_livestock_production_sale`
  - `amanus_livestock_finance_feeding`, `amanus_livestock_finance_health`, `amanus_livestock_finance_production`, `amanus_livestock_finance_operations`
- **Extension optionnelle MRP (`P2`, non `auto_install`)** : **`amanus_livestock_feeding_mrp`** (`depends: ['amanus_livestock_feeding', 'mrp', 'mrp_account']`). `amanus_livestock_feeding` ne dépend **jamais** de `mrp` : une exploitation qui achète ses aliments finis n'installe pas `mrp`.

---

## 4. Architecture fonctionnelle et technique

- **Multi-company & Multi-exploitations (2 niveaux)** :
  - Niveau 1 : `company_id` (`res.company`) natif Odoo pour l'isolation comptable et légale entre sociétés.
  - Niveau 2 : `farm_id` (`amanus.farm` rattaché à `res.company` et à un entrepôt `stock.warehouse`) + `allowed_farm_ids` sur `res.users` + règles `ir.rule` transversales (et groupe Direction consolidée).
- **Sites, bâtiments et enclos** : `amanus.enclosure` (bâtiment, étable, bergerie, chèvrerie, enclos) avec espèces autorisées, capacité maximale et taux d'occupation.
- **Lots multi-espèces (CDC § 3.3)** : `amanus.herd.lot` contient `line_ids` (`amanus.herd.lot.line`, couple `lot_id` + `species_id` + `breed_id` optionnel). Les pesées (`amanus.weighing`), rations (`amanus.ration.assignment`), distributions (`amanus.feed.distribution`), traitements (`amanus.treatment`) et coûts s'imputent sur `animal_id` ou `lot_line_id` pour garantir la séparation par espèce.
- **Modèles métier principaux** : `amanus.species`, `amanus.breed`, `amanus.farm`, `amanus.enclosure`, `amanus.animal` (avec `father_id`, `mother_id`, `origin_lot_line_id`, statuts), `amanus.herd.lot`, `amanus.herd.lot.line`, `amanus.animal.move`, `amanus.weighing`, `amanus.herd.inventory`, `amanus.audit.log`, `amanus.alert`.
- **Droits & Traçabilité** : 13 profils utilisateurs mappés sur `res.groups` (Consulter / Créer / Modifier / Valider / Approuver / Annuler), `tracking=True` sur champs sensibles + `amanus.audit.log` immuable avec motif obligatoire.
- **Compatibilité Community / Enterprise** : 0 dépendance aux modules Enterprise (`account_accountant`, `account_reports`, `account_budget`, `quality_control`, `approvals`, `planning`, `documents`, `stock_barcode`, `mrp_plm`). Validation CI prévue sur Community et Enterprise.
- **Français, Arabe & RTL** : `i18n/fr.po` (P0) et `i18n/ar.po` (P1) complets, CSS/QWeb directionnellement neutre, polices arabes serveur pour QWeb PDF.
- **Déploiement** : **1 base PostgreSQL dédiée par client** (`DEC-10` **CONFIRMÉE**), tout en conservant `company_id` (`res.company`) sur tous les modèles pour permettre le multi-company à l'intérieur de chaque base cliente.

---

## 5. Modèle financier à 3 niveaux et non-double-comptabilisation

1. **Niveau 1 — Comptabilité générale Odoo (`account`, `l10n_ma`, P0)** : factures clients/fournisseurs, avoirs, règlements, taxes TVA, journaux.
2. **Niveau 2 — Comptabilité analytique Odoo (`analytic` multi-plans, P1)** : axes *Exploitation*, *Espèce*, *Activité*, *Lot / Campagne*.
3. **Niveau 3 — Moteur de coût de revient Amanus (`amanus_livestock_finance`, P1/P2)** : coût par animal/lot/production, répartition des charges indirectes par clés configurables, budgets (`amanus.budget`).

### Règles anti-double comptabilisation
- **Articles stockés (aliments, médicaments)** : la facture fournisseur alimente uniquement la comptabilité générale. C'est la **sortie de stock validée** (distribution alimentaire ou traitement) qui impute le coût au lot/animal.
- **Achats d'animaux & frais annexes** : constituent le coût d'acquisition initial de l'animal ou de la `lot_line_id`.
- **Individualisation progressive & Ventes partielles** : transfert exact au prorata sans création ni duplication de coût ($C_{\text{lot}}' + \sum c_i = C_{\text{lot}}$). Mortalité figée en perte économique.
- **Décisions comptables** : `Q-03` (`account` + `l10n_ma` Community) et `Q-04` (suivi analytique du cheptel sans écritures automatiques d'actifs biologiques) sont **CONFIRMÉES**. Restent à arbitrer en Phase 2 : prorata d'individualisation (`Q-06`), clés de répartition indirecte (`Q-08`) et mode de valorisation des stocks (`Q-09`).

---

## 6. Intégration optionnelle MRP et nutrition (P2)

Conformément aux documents [11](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/11_MRP_MANUFACTURING_INTEGRATION.md), [12](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/12_NUTRITION_FORMULATION_AND_TRACEABILITY.md) et [13](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/13_TRACEABILITY_AND_NUTRITION_TECHNICAL_VALIDATION.md), cette extension est **optionnelle et classée P2** (sans modifier le périmètre V1) :
- **Fabrication (`mrp` + `mrp_account`, vérifiés `LGPL-3` en 19.0)** : `mrp.bom` (recettes d'aliments composés) et `mrp.production` (ordres de fabrication avec `qty_producing`, `stock.scrap` pour pertes, `extra_cost` pour frais indirects atelier).
- **Versioning des recettes** : unicité SQL des versions sur `mrp.bom`, dates `effective_from`/`effective_to`, archivage des anciennes versions et blocage de modification si un OF est déjà validé.
- **Calcul nutritionnel sur Matière Sèche (MS)** : profils MP (`MS %`, `Humidité %`, PB, Énergie, Fibres, MG, Ca, P en base MS), calcul pondéré avec conversion vers Matière Brute, gestion explicite des valeurs `False` (% de masse renseignée) et bandeau permanent distinguant le **calcul indicatif** de la **validation zootechnique**.
- **Traçabilité multi-lots & retours** : lien `stock_move_id` sur `amanus.feed.distribution.line` + lecture des `stock.move.line` (`lot_id` + `quantity`) et déduction des retours (`origin_returned_move_id`) pour remonter d'un lot de MP jusqu'aux exploitations, lots et animaux exposés, avec alertes de rappel (`amanus.alert`).
- **Coût de revient** : les MP consommées entrent dans la valeur de l'aliment fini fabriqué (`_cal_price()`), qui n'est imputé au cheptel qu'au moment de la distribution.

---

## 7. Questions ouvertes (`Q-01` à `Q-11`)

| ID | Question reformulée | Impact | Blocage | Recommandation |
|---|---|---|---|---|
| **Q-01** | Lots mixtes multi-espèces (`amanus.herd.lot` + `amanus.herd.lot.line`, CDC § 3.3). | Structure cœur de `herd`, pesées, rations, coûts | **CONFIRMÉE — Non bloquante** | Décision retenue : conservation des lots mixtes multi-espèces (`lot` + `lot.line`) conformément au CDC § 3.3 (`DEC-03`). |
| **Q-02** | Topologie de déploiement : 1 base PostgreSQL dédiée par client (multi-company possible dans chaque base). | Sécurité `ir.rule`, isolation, backups, exploitation | **CONFIRMÉE — Non bloquante** | Décision retenue : 1 base PostgreSQL dédiée par client (`DEC-10`). |
| **Q-03** | Socle comptable (`FI004`) : Odoo 19 Community avec `account` et `l10n_ma` (Enterprise non obligatoire). | Flux comptables, périmètre licences | **CONFIRMÉE — Non bloquante** | Décision retenue : Odoo 19 Community avec `account` et `l10n_ma` (`DEC-11`). |
| **Q-04** | Valorisation du cheptel en V1 : suivi analytique sans écritures automatiques d'actifs biologiques. | Modèle comptable `l10n_ma` et clôtures | **CONFIRMÉE — Non bloquante** | Décision retenue : suivi analytique uniquement en V1 (`DEC-11`). |
| **Q-05** | Vente au poids réel (`VE007`) maintenue en **P0 / V1.0**. | Périmètre V1.0 de `amanus_livestock_sale` | **CONFIRMÉE — Non bloquante** | Décision retenue : `VE007` en P0 / V1.0 (`DEC-12`). |
| **Q-06** | Individualisation : proratiser les coûts du lot par **tête** ou par **poids** ? | Algorithme transfert coût (`finance`) | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | Prorata par tête par défaut |
| **Q-07** | Blocages sanitaires (`VE011`) : strictement bloquants ou dérogatoires avec motif Direction/Vétérinaire ? | Workflow `sale_health` (P1) | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | Dérogatoire tracé dans `amanus.audit.log` |
| **Q-08** | Quelles clés de répartition des charges indirectes livrer en P1 et à quelle fréquence ? | Moteur analytique (`finance` P1) | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | Effectif moyen + poids + manuel % |
| **Q-09** | Valorisation des stocks (`stock_account`) : manuelle/périodique ou automatisée temps réel (CUMP/FIFO) ? | Paramétrage `product.category` | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | CUMP / périodique selon maturité comptable client |
| **Q-10** | Confirmer Arabe + RTL complet (`AD005`) en **V1.1 (P1)** et Français en **V1.0 (P0)** ? | Planning V1.0 vs V1.1 | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | FR en V1.0, AR+RTL en V1.1 (conforme CDC § 14.13) |
| **Q-11** | Volumétrie cible maximale (animaux actifs, fermes, utilisateurs simultanés) ? | Dimensionnement serveur, index SQL | **EN ATTENTE DE DÉCISION** *(Non bloquant démarrage Phase 2)* | Définir 3 profils cibles (petit, moyen, grand groupe) |

---

## 8. Contradictions et informations manquantes relevées entre documents

1. **Vente au poids (`VE007`)** : présente en § 18.10 mais absente du tableau de priorités § 14.9 du CDC → **Résolue (`DEC-12` / `Q-05` : confirmée en P0 / V1.0)**.
2. **Santé P0 vs P1** : `01 — GENERAL_ANALYSIS.md` évoquait les blocages sanitaires sans préciser qu'ils sont **P1** dans le CDC § 14.5/14.9 → résolu dans [07_P0_P1_P2_FINAL_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/07_P0_P1_P2_FINAL_MATRIX.md).
3. **Traçabilité distribution (`lot_id` vs `stock_move_id`)** : `12` proposait un `Many2one lot_id` insuffisant pour le multi-lots → corrigé dans `13` via `stock_move_id` / `stock.move.line`.
4. **Points techniques à vérifier sur instance Odoo 19.0 live** : taux/exonérations TVA agricole dans `l10n_ma` 19.0, rendu Arabe RTL des PDF QWeb et `spreadsheet_dashboard` sur Linux, et exécution CI sur Odoo 19 Enterprise.

---

## 9. Estimation et roadmap consolidées

| Palier | Charge indicative | Fourchette (± 15–20 %) | Périmètre |
|---|---:|---:|---|
| **V1.0 (P0)** | **125 JH** *(22 Config + 103 Dev)* | 105 – 150 JH | Socle, fermes/sécurité, cheptel (`lot` + `lot.line`), achats/ventes, alim/santé P0, finance P0, dashboard P0 |
| **V1.1 (P1)** | **144 JH** *(13 Config + 131 Dev)* | 120 – 170 JH | Reproduction, production/qualité, quarantaines/attente, analytique/coûts, opérations, RTL/PDF/Excel |
| **Sous-total V1 (P0 + P1)** | **269 JH** | **225 – 320 JH** | **Périmètre V1 complet** |
| **P2 général** | **48 JH** | 40 – 58 JH | Budgets, campagnes comparatives, analyses avancées |
| **TOTAL PÉRIMÈTRE INITIAL (V1 + P2 général)** | **317 JH** | **265 – 378 JH** | **Hors extension optionnelle MRP & Nutrition** |
| **Extension optionnelle MRP & Nutrition (P2)** | **+19 à 28 JH supplémentaires** | *En sus des 317 JH* | `amanus_livestock_feeding_mrp` complet (docs 11–13) : fabrication, versioning BoM, calcul MS, traçabilité multi-lots |

*Note : Estimations strictement indicatives et non contractuelles. L'extension MRP & Nutrition (`19 à 28 JH` selon [13_TRACEABILITY_AND_NUTRITION_TECHNICAL_VALIDATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/13_TRACEABILITY_AND_NUTRITION_TECHNICAL_VALIDATION.md)) s'ajoute aux `317 JH` du périmètre initial ([08_ESTIMATION_REVIEW.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/08_ESTIMATION_REVIEW.md)) si elle est activée. Principaux facteurs de variation : complexité des lots mixtes multi-espèces, nombre de gabarits PDF RTL, valorisation comptable générale du cheptel, et couverture des clés de répartition analytique.*
