# D2.5 — RAPPORTS, TABLEAUX DE BORD ET DOCUMENTS (FR P0 / AR RTL P1)

Ce document spécifie les tableaux de bord (`spreadsheet_dashboard` + vues Pivot/Graph), les rapports PDF (QWeb) et les exports Excel (`xlsxwriter`) pour **Amanus Livestock**, en intégrant la décision **`Q-10` (`DEC-13`)** : **Français en V1.0 (P0)** et **Arabe + RTL complet en V1.1 (P1)**.

---

## 1. Tableaux de bord (`spreadsheet_dashboard` & Vues analytiques)

| Tableau de bord | Priorité | Profils cibles | Indicateurs clés (KPIs) |
|---|---|---|---|
| **1. Tableau de bord Général** | **P0** | Direction, Resp. Exploitation | Effectif total, par espèce/ferme, lots actifs, naissances, mortalités, ventes, achats, valeur stocks. |
| **2. Tableau de bord Cheptel** | **P0/P1** | Gestionnaire Cheptel, Resp. Exploitation | Effectifs par espèce/sexe/âge/statut, entrées/sorties, évolution pondérale & GMQ (P1). |
| **3. Tableau de bord Alimentation** | **P0/P1** | Resp. Alimentation | Consommation théorique vs distribuée, stock disponible, alertes rupture, pertes & coûts alimentaires (P1). |
| **4. Tableau de bord Sanitaire** | **P1** | Resp. Sanitaire / Vétérinaire | Interventions, traitements en cours, vaccins réalisés/en retard, quarantaines, taux mortalité, coûts santé. |
| **5. Tableau de bord Reproduction** | **P1** | Resp. Reproduction | Reproducteurs actifs, saillies/IA, gestations confirmées, mises bas, taux prolificité, mortalité néonatale. |
| **6. Tableau de bord Production** | **P1** | Resp. Production | Quantités produites (lait/jour, œufs, miel, laine), conforme vs non conforme, pertes, rendements. |
| **7. Tableau de bord Financier & Rentabilité** | **P1** | Direction, Comptable | Revenus, charges, résultat analytique, coût par animal/lot, rentabilité par **ferme, espèce et lot**, budget/réalisé (P2). |

*Règle d'adaptation dynamique* : chaque tableau de bord n'affiche que les indicateurs des modules Amanus activés sur la base cliente.

---

## 2. Documents PDF (QWeb) et Exports Excel (`xlsxwriter`)

### Documents opérationnels et rapports PDF
- **P0 (FR)** :
  - **Fiches animales** (identité, boucles, parents, localisation, pesées, mouvements).
  - **Bons d'entrée et de sortie cheptel** (achats, transferts inter-fermes, ventes).
  - **Documents commerciaux standards** (Devis, Commandes, Bons de livraison avec poids réel `VE007`, Factures `l10n_ma`).
- **P1 (FR + AR RTL)** :
  - **États de stock** (aliments, médicaments avec lots/péremptions, productions).
  - **Rapports de synthèse** : Cheptel, Mouvements, Pesées/GMQ, Sanitaire, Reproductif, Production, Achats, Ventes, Financier & Rentabilité.
  - Chaque rapport PDF comporte obligatoirement : nom de l'entreprise, logo, titre, période, filtres appliqués, données, totaux et date de génération (CDC § 12.7).

### Exports Excel (`xlsxwriter`, P1)
- Export natif des vues Listes/Pivot en P0 ; générateurs `xlsxwriter` dédiés en P1 pour les rapports officiels avec mise en forme (en-tête société, critères de filtrage, formules de totaux).

---

## 3. Exigences Français (P0) et Arabe RTL (P1) — Tests techniques requis

- **Dès P0 (architecture compatible `Q-10`)** :
  - Toutes les chaînes de caractères Python/XML marquées pour traduction (`_()`, `i18n/fr.po`).
  - Vues XML et templates QWeb conçus **sans positionnement directionnel codé en dur** (`text-align: start`, `margin-inline-start` au lieu de `left`/`right`).
- **En P1 (livraison Arabe + RTL complet)** :
  - Livraison des fichiers `i18n/ar.po` complets sur les 11 modules + ponts.
  - **Tests techniques obligatoires sur instance Linux Odoo 19.0 (non supposés validés à ce stade)** :
    1. Vérification du rendu des polices arabes (`fonts-noto` / `fonts-dejavu`) dans `wkhtmltopdf` (absence de caractères carrés ou inversés).
    2. Vérification de l'inversion RTL des tableaux QWeb PDF (colonnes, alignement des montants MAD et unités kg/L).
    3. Vérification du comportement RTL de `spreadsheet_dashboard` et des graphiques OWL.
