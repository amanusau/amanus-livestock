# 02 — AUDIT DE COUVERTURE DES EXIGENCES DU CAHIER DES CHARGES

Ce document vérifie que l'ensemble des exigences du [CAHIER DES CHARGES FONCTIONNEL.docx](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx) est bien couvert par l'analyse, sans omission ni distorsion entre le texte détaillé (Parties 03–08) et la matrice Fit & Gap (Partie 09).

---

## 1. Vérification quantitative de la matrice Fit & Gap

| Domaine (Partie 09) | IDs CDC | Nb exigences | Couvert dans `03 — FIT_GAP_MATRIX.md` | État après audit |
|---|---|---:|---|---|
| Socle fonctionnel | `F001` – `F010` | 10 | 10 / 10 | Validé (précision RTL/FR P0 vs P1) |
| Module 01 — Cheptel | `CH001` – `CH012` | 12 | 12 / 12 | Validé (modèle lots mixtes renforcé) |
| Module 02 — Alimentation | `AL001` – `AL010` | 10 | 10 / 10 | Validé |
| Module 03 — Santé | `SA001` – `SA010` | 10 | 10 / 10 | Validé |
| Module 04 — Reproduction | `RE001` – `RE010` | 10 | 10 / 10 | Validé |
| Module 05 — Production | `PR001` – `PR010` | 10 | 10 / 10 | Validé |
| Module 06 — Achats | `AC001` – `AC010` | 10 | 10 / 10 | Validé (`stock_account` précisé) |
| Module 07 — Ventes | `VE001` – `VE012` | 12 | 12 / 12 | Validé (`VE007` arbitrage P0/P1 signalé) |
| Module 08 — Finance | `FI001` – `FI010` | 10 | 10 / 10 | Corrigé (séparation P0 natif / P1 analytique) |
| Module 09 — Opérations | `OP001` – `OP010` | 10 | 10 / 10 | Validé |
| Module 10 & 11 — Reporting & Admin | `RP001`–`RP006`, `AD001`–`AD005` | 11 | 11 / 11 | Validé |
| **TOTAL** | — | **115** | **115 / 115** | **100 % couvert** |

---

## 2. Exigences transversales hors tableau 18 (Parties 03–08 & 10–12)

L'audit a vérifié la prise en compte des exigences détaillées qui n'apparaissent pas toujours sous forme de ligne dédiée dans les tableaux 18.3–18.13 :

| Exigence CDC | Source CDC | Statut dans l'analyse | Observation d'audit |
|---|---|---|---|
| **Lots multi-espèces avec suivi séparé** | § 3.3 | **Corrigé en audit** | Doit être supporté nativement par `amanus.herd.lot.line` (suivi séparé effectifs, pesées, rations, traitements, coûts). |
| **Sortie temporaire et retour** | § 3.6 | **À intégrer explicitement** | Mentionné dans `amanus.animal.move` ; prévoir un statut/sous-type dédié sans sortir définitivement l'animal du patrimoine. |
| **Distinction quantité théorique / distribuée / consommée** | § 4.7 | **Couvert** | Pris en compte dans `amanus.feed.distribution` (`AL005`–`AL007`). |
| **Distinction mort-nés vs nés vivants puis décédés** | § 5.8, § 6.7 | **Couvert** | Pris en compte dans `amanus_livestock_health` et `amanus_livestock_reproduction`. |
| **Liens de parenté dès le socle** | § 14.6 | **Couvert** | Champs `father_id` / `mother_id` prévus dans `amanus_livestock_herd` dès P0. |
| **Désactivation sans perte d'historique** | § 17.6.2 | **Couvert** | Drapeaux d'activation métier dans `res.config.settings` plutôt que désinstallation technique. |
| **Séparation des responsabilités (création / validation / approbation)** | § 16.8 | **Couvert** | Groupes Odoo + workflows d'approbation configurables. |
| **RPO / RTO, sauvegardes, supervision** | § 21.10–21.13 | **Couvert en architecture** | À dimensionner lors de la Phase 3 (Préparation environnement) selon le modèle de déploiement retenu. |
| **Exclusions V1** (cultures, pâturages, abattoirs, paie complète, IA, ONSSA, offline) | § 1.8, § 22.5 | **Respecté** | Aucune dérive de périmètre détectée. |
