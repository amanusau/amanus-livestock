# 10 — RECOMMANDATIONS FINALES ET SYNTHÈSE D'AUDIT

Ce document conclut la mission d'audit et de consolidation en présentant les points validés, les corrections apportées, les incertitudes restantes, les décisions bloquantes et les conditions préalables au démarrage de la conception technique détaillée.

---

## 1. Synthèse de l'audit

### Points validés
- **Couverture intégrale du cahier des charges** : les **115 exigences** de la Partie 09 et les exigences transversales (Parties 03–08, 10–12) sont entièrement couvertes sans aucun `GAP` fonctionnel.
- **Découpage modulaire en 11 modules + micro-modules ponts (`auto_install: True`)** : garantit l'activation indépendante par activité cliente et l'absence de dépendance circulaire.
- **Approche Cheptel dédié vs Stock matériel Odoo** : la séparation entre modèles zootechniques (`amanus.animal`, `amanus.herd.lot`) et stocks matériels (`stock`, `product_expiry`) est validée.
- **Compatibilité structurelle Odoo 19 Community** : les 10 modules Odoo évalués (`spreadsheet_dashboard`, `stock_landed_costs`, `product_expiry`, `purchase_requisition`, `hr`, `project`, `maintenance`, `account`, `analytic`, `l10n_ma`) existent tous en licence `LGPL-3` dans `odoo/odoo` branche `19.0`.

### Points corrigés lors de cet audit
1. **Retrait de `l10n_ma` des `depends` de `amanus_livestock_core`** : évite de forcer `account` dans le socle technique (`l10n_ma` déplacé au niveau Finance / Déploiement Maroc).
2. **Prise en compte réelle de `stock_account`** : `purchase_stock` et `sale_stock` dépendent directement de `stock_account` en Odoo 19.0 ; l'optionnalité porte sur le mode de valorisation des catégories d'articles, non sur le module.
3. **Maintien par défaut des lots mixtes multi-espèces (`amanus.herd.lot.line`)** conformément au CDC § 3.3, la règle « 1 lot = 1 espèce » n'étant présentée que comme alternative soumise à décision.
4. **Clarification de l'architecture financière à 3 couches** (Comptabilité générale `account` P0 / Analytique `analytic` P1 / Moteur de coût de revient Amanus P1-P2) avec règles anti-double comptabilisation.
5. **Alignement strict de la matrice P0 / P1 / P2** (Santé de base P0 vs Quarantaine/Attente/Blocages P1 ; FR P0 vs AR RTL P1 ; Finance P0 vs P1).
6. **Réconciliation complète de l'estimation** : **125 JH** (P0) + **144 JH** (P1) = **269 JH** (V1 complète) + **48 JH** (P2) = **317 JH** (Total global indicatif).

### Points encore incertains (à vérifier sur instance Odoo 19.0 live)
- Comportement détaillé des taux/exonérations de TVA agricole marocaine dans `l10n_ma` v19.0.
- Rendu exact des rapports QWeb PDF et de `spreadsheet_dashboard` en mode Arabe RTL sur serveur Linux cible.
- Compatibilité effective à l'exécution sur **Odoo 19 Enterprise** (non vérifiable sans exécution de tests en CI sur l'édition Enterprise).

### Décisions bloquantes attendues d'Amanus
1. **Q-01** : Maintien des lots mixtes multi-espèces (`lot.line`) vs règle « 1 lot = 1 espèce ».
2. **Q-02** : Topologie de déploiement (1 base PostgreSQL par client vs base mutualisée multi-entreprises).
3. **Q-03** : Suffisance d'`account` + `l10n_ma` Community vs recours à Enterprise (`account_accountant`).
4. **Q-04** : Traitement comptable des naissances/mortalités (analytique uniquement vs comptabilité générale).
5. **Q-05** : Confirmation de la vente au poids (`VE007`) en P0.

---

## 2. Conditions nécessaires avant de démarrer la conception technique détaillée (Phase 2)

1. **Validation formelle des 5 décisions bloquantes** (`Q-01` à `Q-05`) et de la **matrice P0/P1/P2 finale** ([07_P0_P1_P2_FINAL_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/07_P0_P1_P2_FINAL_MATRIX.md)).
2. **Gel du périmètre V1.0 (P0)** (~125 JH) distinct du palier **V1.1 (P1)** (~144 JH).
3. **Mise en place d'une instance de référence Odoo 19.0 Community** (+ environnement de test Enterprise si disponible) pour lever les 3 points techniques restants (`l10n_ma`, RTL PDF, `spreadsheet_dashboard`).
4. **Validation des règles de gestion financières** (avec un comptable marocain si écritures automatiques sur cheptel retenues).
