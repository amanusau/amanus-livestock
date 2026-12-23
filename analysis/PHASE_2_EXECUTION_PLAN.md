# PLAN D'EXÉCUTION — PHASE 2 : CONCEPTION FONCTIONNELLE ET TECHNIQUE DÉTAILLÉE

**Statut** : Prêt au démarrage (toutes les décisions bloquantes `Q-01` à `Q-05` sont clôturées)  
**Référentiel d'entrée** : [MASTER_ARCHITECTURE_AND_DECISIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/MASTER_ARCHITECTURE_AND_DECISIONS.md)  
**Périmètre** : Conception et spécification uniquement — **aucun développement de code Python, XML ou JS** durant cette phase.

---

## 1. Objectifs de la Phase 2

1. Transformer l'architecture validée et le cahier des charges en **spécifications fonctionnelles et techniques détaillées** prêtes pour l'implémentation.
2. Modéliser précisément les **schémas de données** (modèles, champs, relations, contraintes SQL/Python, indexation) de chacun des 11 modules principaux et des micro-modules ponts.
3. Formaliser les **workflows, statuts, transitions et règles de validation** (notamment individualisation progressive, ventes partielles de lots, vente au poids, blocages sanitaires et proratisation financière).
4. Détailler la **matrice de sécurité** (`res.groups`, `ir.model.access.csv`, `ir.rule` multi-exploitations `allowed_farm_ids`) pour les 13 profils utilisateurs.
5. Lever les **6 arbitrages structurants non bloquants (`Q-06` à `Q-11`)** et valider les **3 points techniques** sur une instance de référence Odoo 19.0 Community.

---

## 2. Livrables de conception attendus

| Livrable | Contenu attendu |
|---|---|
| **D2.1 — Spécifications fonctionnelles et techniques par module** | Description détaillée des écrans (vues liste/formulaire/kanban/pivot), champs, méthodes métier, contraintes et règles de gestion. |
| **D2.2 — Modèle Conceptuel et Logique de Données (MCD/MLD)** | Diagrammes entité-relation, clés étrangères, index de performance et contraintes d'unicité/cohérence. |
| **D2.3 — Diagrammes de flux et d'états** | Machines à états (animal, lot, quarantaine, traitement, gestation, demande d'achat, alerte) et flux inter-modules. |
| **D2.4 — Matrice détaillée des droits et sécurité** | Définition exacte des groupes Odoo, droits CRUD et règles `ir.rule` par ferme (`farm_id`) et par société (`company_id`). |
| **D2.5 — Spécifications des rapports, tableaux de bord et RTL** | Maquettes des tableaux de bord `spreadsheet_dashboard`, gabarits QWeb PDF (FR + AR RTL), exports `xlsxwriter`. |
| **D2.6 — Cahier de recette et cas de test** | Scénarios de tests unitaires, fonctionnels, d'intégration E2E, de sécurité et de compatibilité Community/Enterprise. |

---

## 3. Ordre recommandé de conception des 11 modules (+ ponts)

La conception suit l'ordre strict du graphe de dépendances pour figer les interfaces amont avant les modules consommateurs :

| Lot | Modules à concevoir | Dépendances amont | Priorité couverte |
|---|---|---|---|
| **Lot 1 — Socle** | 1. `amanus_livestock_core` | Odoo `base`, `mail`, `stock` | P0 (P1 alertes/RTL) |
| **Lot 2 — Cœur Cheptel** | 2. `amanus_livestock_herd` | `core` | P0 (P1 GMQ/généalogie/QR) |
| **Lot 3 — Flux Commerciaux & Stocks** | 3. `amanus_livestock_purchase`<br/>4. `amanus_livestock_sale` | `herd`, `purchase_stock`, `stock_landed_costs`, `sale_stock` | P0 (incl. vente au poids `VE007`) / P1 |
| **Lot 4 — Conduite Technique P0/P1** | 5. `amanus_livestock_feeding`<br/>6. `amanus_livestock_health` | `herd`, `stock`, `product_expiry` | P0 / P1 |
| **Lot 5 — Cycle Biologique & Productions P1** | 7. `amanus_livestock_reproduction`<br/>8. `amanus_livestock_production` | `herd`, `stock`, `product_expiry` | P1 / P2 |
| **Lot 6 — Finance, Opérations & Ponts** | 9. `amanus_livestock_finance`<br/>10. `amanus_livestock_operations`<br/>+ **7 micro-modules ponts** (`sale_health`, `production_health`, `production_sale`, `finance_*`) | `core`, `herd`, `account`, `analytic`, `l10n_ma`, `hr`, `project`, `maintenance` | P1 / P2 *(Finance P0 couverte par `account` + `l10n_ma`)* |
| **Lot 7 — Pilotage & Transverse** | 11. `amanus_livestock_reporting` | Tous modules installés, `spreadsheet_dashboard` | P0 / P1 / P2 |
| *(Option P2 — hors V1)* | *`amanus_livestock_feeding_mrp`* | `feeding`, `mrp`, `mrp_account` | P2 *(conception différée sauf activation)* |

---

## 4. Dépendances fonctionnelles et techniques à verrouiller en conception

- **Règles d'isolation `ir.rule` multi-exploitations** : conception uniforme entre modèles Amanus et modèles natifs Odoo (`stock.warehouse`, `stock.picking`, `purchase.order`, `sale.order`).
- **Invariants de conservation d'effectifs et de coûts** :
  - `amanus.herd.lot.line.current_qty >= 0` lors de l'individualisation progressive et des ventes partielles.
  - Conservation exacte des coûts ($C_{\text{lot}}' + \sum c_i = C_{\text{lot}}$) et absence de double comptabilisation entre factures et sorties de stock.
- **Contrats d'interface des 7 ponts (`auto_install: True`)** : points d'extension propres (méthodes hooks) pour que les modules principaux restent 100 % fonctionnels s'ils sont installés seuls.
- **Compatibilité Odoo 19 Community / Enterprise** : aucune référence à des vues ou modèles Enterprise ; héritages XML basés uniquement sur les modules `LGPL-3` de la branche `19.0`.

---

## 5. Validations attendues pendant et en fin de Phase 2 (avant développement)

1. **Arbitrages structurants (`Q-06` à `Q-11`) à clôturer avec Amanus** :
   - `Q-06` : prorata d'individualisation (tête vs poids).
   - `Q-07` : blocages sanitaires stricts vs dérogatoires tracés.
   - `Q-08` : clés de répartition des charges indirectes prioritaires en P1.
   - `Q-09` : mode de valorisation des stocks (`stock_account` manuelle/périodique vs CUMP/FIFO temps réel).
   - `Q-10` : confirmation de l'Arabe RTL (`AD005`) en V1.1 (P1) et Français en V1.0 (P0).
   - `Q-11` : volumétrie cible pour dimensionnement et tests de charge.
2. **Vérifications techniques sur instance Odoo 19.0 Community de référence** :
   - Comportement de `l10n_ma` v19.0 sur les taux/exonérations de TVA agricole au Maroc.
   - Rendu QWeb PDF et `spreadsheet_dashboard` en mode Arabe RTL sur serveur Linux.
3. **Validation des recommandations architecturales (`DEC-02`, `DEC-04` à `DEC-09`)** par Amanus.

---

## 6. Critères de sortie de la Phase 2 (Go / No-Go Développement)

La Phase 2 est considérée comme achevée et le développement (Phase 3/4) peut démarrer uniquement lorsque :
- [ ] Tous les livrables **D2.1 à D2.6** sont rédigés et revus.
- [ ] Les questions **`Q-06` à `Q-11`** et les recommandations **`DEC-02`, `DEC-04` à `DEC-09`** sont formellement validées par Amanus.
- [ ] Le périmètre **V1.0 (P0 — 125 JH indicatifs)** et **V1.1 (P1 — 144 JH indicatifs)** est signé sans ambiguïté.
- [ ] L'instance de test **Odoo 19.0 Community** (+ Enterprise si ciblée pour tests croisés) est opérationnelle et les vérifications `l10n_ma` / RTL sont concluantes.
