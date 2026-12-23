# 01 — AUDIT DES 10 DOCUMENTS D'ANALYSE EXISTANTS

**Périmètre audité** : Les 10 documents du dossier `analysis/` confrontés au [CAHIER DES CHARGES FONCTIONNEL.docx](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx) (v1.0, 187 pages) et aux sources réelles d'**Odoo 19.0** (`odoo/odoo` branche `19.0`).

---

## 1. Synthèse de l'audit

L'analyse initiale pose une base structurée et couvre les 115 exigences de la Partie 09 du cahier des charges. Toutefois, l'audit technique et fonctionnel a mis en évidence **12 anomalies** (3 critiques, 5 élevées, 3 moyennes, 1 faible) portant principalement sur :
- La vérification incomplète des dépendances transitives d'Odoo 19.0 (notamment `stock_account` tiré par `purchase_stock` et `sale_stock`, et `l10n_ma` placé à tort dans le socle `core`).
- Des incohérences de priorisation P0/P1/P2 entre documents (santé, quarantaine, ventes au poids, traductions FR/AR, finance P0 vs P1).
- Un manque de précision sur la modélisation des lots mixtes multi-espèces et sur l'architecture financière à 3 couches.
- Une ventilation imprécise des charges de configuration (35 JH) entre P0 et P1 dans l'estimation (269 JH V1 vs 317 JH total).

---

## 2. Registre des anomalies identifiées

### AUD-01 — Dépendance erronée de `l10n_ma` dans `amanus_livestock_core`
- **Document et section** : [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md) (§ 1) & [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) (§ 1).
- **Description** : `l10n_ma` est listé dans les `depends` obligatoires de `amanus_livestock_core`. Dans Odoo 19.0 (`addons/l10n_ma/__manifest__.py`), `l10n_ma` dépend de `['base', 'account']`. Cela force l'installation de la comptabilité/facturation et du plan comptable marocain dans le socle même pour un usage minimal cheptel ou une société non marocaine.
- **Gravité** : **Critique**.
- **Correction recommandée** : Retirer `l10n_ma` des `depends` de `amanus_livestock_core`. Le déplacer comme dépendance ou module de configuration dans `amanus_livestock_finance` (ou un profil d'installation Maroc).
- **Décision attendue d'Amanus** : Confirmer si l'installation par défaut cible exclusivement des sociétés marocaines (auquel cas `l10n_ma` reste installé au déploiement, mais hors `depends` technique du socle).

---

### AUD-02 — Affirmation inexacte sur le caractère optionnel de `stock_account`
- **Document et section** : [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) (§ 4).
- **Description** : Le document indique : *"garder la valorisation comptable automatique (`stock_account`) optionnelle par paramétrage"*. Or, dans Odoo 19.0, `addons/purchase_stock/__manifest__.py` et `addons/sale_stock/__manifest__.py` dépendent **directement** de `stock_account` (qui lui-même dépend de `['stock', 'account']`).
- **Gravité** : **Élevée**.
- **Correction recommandée** : Reconnaître que `stock_account` est automatiquement installé dès lors que `purchase_stock` ou `sale_stock` est utilisé. Ce qui est optionnel par paramétrage sur les catégories d'articles (`product.category`), c'est le mode de valorisation comptable automatisée (anglo-saxonne / temps réel vs manuelle/périodique), et non l'installation du module `stock_account`.
- **Décision attendue d'Amanus** : Valider le mode de valorisation des stocks d'aliments/médicaments/produits (manuelle périodique vs automatisée en temps réel).

---

### AUD-03 — Dépendances transitives Odoo 19 non documentées
- **Document et section** : [02 — ODOO_19_COMMUNITY_SCOPE.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/02%20%E2%80%94%20ODOO_19_COMMUNITY_SCOPE.md) (§ 1 & § 3) & [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) (§ 1).
- **Description** : Plusieurs affirmations sur Odoo 19.0 n'étaient pas appuyées par les chemins exacts des manifests (ex. `spreadsheet_dashboard` dépend de `spreadsheet` ; `stock_landed_costs` dépend de `stock_account` et `purchase_stock` ; `project` dépend de `analytic`, `resource`, `mail`, etc.). De plus, le § 3 de `02` laissait certains points en « À vérifier » sans préciser le statut exact des modules dans la branche `19.0`.
- **Gravité** : **Élevée**.
- **Correction recommandée** : Intégrer la vérification complète sur les `__manifest__.py` réels de la branche `19.0` (objet du livrable `03_ODOO_COMMUNITY_VERIFICATION.md`).

---

### AUD-04 — Sous-spécification du modèle de lots mixtes multi-espèces
- **Document et section** : [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md) (§ 2) & [10 — OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/10%20%E2%80%94%20OPEN_QUESTIONS.md) (Q3).
- **Description** : Le cahier des charges (section 3.3) autorise explicitement les lots multi-espèces (ex. 60 ovins + 20 caprins) tout en imposant un suivi séparé des effectifs, poids, traitements et consommations par espèce. L'analyse initiale mentionne `amanus.herd.lot.line` mais sans détailler comment les pesées, rations, traitements et coûts s'attachent à la ligne espèce plutôt qu'à l'en-tête du lot.
- **Gravité** : **Critique**.
- **Correction recommandée** : Modéliser `amanus.herd.lot.line` (couple `lot_id` + `species_id` + `breed_id` optionnel) comme unité d'imputation technique obligatoire pour les effectifs collectifs, pesées, rations, traitements collectifs et coûts. Conserver les lots mixtes comme comportement par défaut, et ne présenter « 1 lot = 1 espèce » que comme option de simplification soumise à arbitrage.
- **Décision attendue d'Amanus** : Confirmer le maintien des lots mixtes ou l'adoption de la règle simplifiée « 1 lot = 1 espèce ».

---

### AUD-05 — Confusion entre Finance P0 (comptabilité de base) et Finance P1 (analytique/coût de revient)
- **Document et section** : [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md) (§ 9) & [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) (§ 1).
- **Description** : Le module `amanus_livestock_finance` mélange des fonctions P0 (revenus, charges, factures, règlements via `account` natif) et des fonctions P1/P2 (coût de revient animal/lot, répartition indirecte, budgets). De plus, il est marqué « optionnel », alors que l'intégration comptable de base (`P0`) est indispensable dès la V1.
- **Gravité** : **Élevée**.
- **Correction recommandée** : Séparer clairement la couche **Finance P0** (couverte par `account` + `l10n_ma` + ponts Achats/Ventes) du module optionnel **`amanus_livestock_finance`** (P1 analytique, coût de revient, répartition indirecte ; P2 budgets).

---

### AUD-06 — Imprécision sur les flux financiers et risques de double comptabilisation
- **Document et section** : [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md) & [08 — RISKS_AND_RECOMMENDATIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/08%20%E2%80%94%20RISKS_AND_RECOMMENDATIONS.md) (RF-02).
- **Description** : La séparation entre comptabilité générale Odoo, comptabilité analytique Odoo et moteur de coût de revient Amanus n'est pas formalisée par un modèle de flux précis (notamment lors des achats d'aliments stockés puis distribués, vs factures directes, vs individualisation et ventes partielles).
- **Gravité** : **Critique**.
- **Correction recommandée** : Formaliser une architecture financière à 3 couches avec source de vérité unique (voir `05_FINANCIAL_MODEL_REVIEW.md`).

---

### AUD-07 — Incohérences de priorité P0/P1 sur Santé, Quarantaine et Délais d'attente
- **Document et section** : [01 — GENERAL_ANALYSIS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/01%20%E2%80%94%20GENERAL_ANALYSIS.md) (§ 4.3) vs [03 — FIT_GAP_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/03%20%E2%80%94%20FIT_GAP_MATRIX.md) (`SA005`, `SA007`, `VE011`).
- **Description** : `01` présente les blocages sanitaires (quarantaine, délai d'attente) comme un enjeu V1 immédiat sans rappeler qu'ils sont classés **P1** dans le cahier des charges (sections 14.5 et 14.9), alors que la santé P0 couvre uniquement les fiches, interventions, traitements, vaccins et mortalités.
- **Gravité** : **Moyenne**.
- **Correction recommandée** : Aligner tous les documents sur la matrice unique P0/P1/P2 (voir `07_P0_P1_P2_FINAL_MATRIX.md`) : Santé de base = P0 ; Quarantaine, Délais d'attente et Blocages commerciaux = P1.

---

### AUD-08 — Priorité non tranchée de la Vente au poids (`VE007`)
- **Document et section** : [03 — FIT_GAP_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/03%20%E2%80%94%20FIT_GAP_MATRIX.md) (`VE007`) & [04 — CUSTOM_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/04%20%E2%80%94%20CUSTOM_MODULES.md) (§ 8).
- **Description** : Le tableau 14.9 du cahier des charges ne liste pas explicitement la « Vente au poids » (contrairement à l'item `VE007` de la section 18.10). L'analyse initiale l'a classée **P0** sans signaler qu'il s'agit d'une interprétation à confirmer.
- **Gravité** : **Moyenne**.
- **Correction recommandée** : Maintenir `VE007` en P0 recommandé (indispensable pour la vente d'ovins/bovins d'engraissement au Maroc) mais le signaler explicitement comme **arbitrage à confirmer par Amanus**.

---

### AUD-09 — Incohérence mineure sur la priorité des langues FR / AR (`F010`, `AD004`, `AD005`)
- **Document et section** : [03 — FIT_GAP_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/03%20%E2%80%94%20FIT_GAP_MATRIX.md) (§ 1 & § 11).
- **Description** : Dans le CDC (14.13), « Gestion des langues français et arabe » et « Interface arabe RTL » sont en P1. Dans `03`, `AD004` (FR) est P0, tandis que `F010` (FR/AR) et `AD005` (AR/RTL) sont P1.
- **Gravité** : **Faible**.
- **Correction recommandée** : Acter que le **Français est P0** (langue de développement et du CDC) et que l'**Arabe + RTL complet est P1** (conforme CDC 14.13), sauf demande contraire d'Amanus pour la V1.0.

---

### AUD-10 — Imprécision sur l'écart 269 JH vs 317 JH dans l'estimation
- **Document et section** : [09 — ESTIMATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/09%20%E2%80%94%20ESTIMATION.md) (§ 2 & § 3).
- **Description** : Le tableau § 2 totalise 35 JH (Config) + 103 JH (P0) + 131 JH (P1) + 48 JH (P2) = **317 JH** (dont **269 JH** pour V1 P0+P1 hors P2). Cependant, le § 3 additionne les 35 JH de Configuration/Intégration intégralement dans la ligne « V1 Socle + P0 = 138 JH », alors que 13 JH de cette colonne appartiennent en réalité à des modules P1 (`production`, `operations`, `finance` P1, `reporting` P1).
- **Gravité** : **Moyenne**.
- **Correction recommandée** : Ventiler proprement les 35 JH de configuration/intégration entre P0 et P1 (voir `08_ESTIMATION_REVIEW.md`).

---

### AUD-11 — Traitement de la question de déploiement (1 base/client vs mutualisée)
- **Document et section** : [10 — OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/10%20%E2%80%94%20OPEN_QUESTIONS.md) (Q2).
- **Description** : L'analyse oriente vers « 1 base PostgreSQL par client » sans fournir de comparaison structurée (isolation, sécurité, sauvegarde/restauration, évolutivité, maintenance) ni garder le choix neutre avant validation.
- **Gravité** : **Moyenne**.
- **Correction recommandée** : Produire une comparaison objective des deux topologies dans `04_ARCHITECTURE_REVIEW.md` et laisser la décision ouverte à Amanus.

---

### AUD-12 — Absence de vérification explicite des modules bridges vs installation indépendante
- **Document et section** : [05 — MODULE_DEPENDENCIES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/05%20%E2%80%94%20MODULE_DEPENDENCIES.md) (§ 3).
- **Description** : Le principe des modules ponts (`auto_install: True`) est bon, mais les dépendances exactes de chaque module pont et l'absence de dépendance circulaire avec `amanus_livestock_finance` et `amanus_livestock_reporting` n'ont pas été formellement vérifiées.
- **Gravité** : **Élevée**.
- **Correction recommandée** : Formaliser la liste exacte des modules principaux et des modules ponts dans `06_MODULE_DEPENDENCIES_REVIEW.md`.
