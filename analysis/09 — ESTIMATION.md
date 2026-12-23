# 09 — ESTIMATION INDICATIVE DE CHARGE

> **Avertissement important** : Cette estimation est **strictement indicative et non contractuelle**. Elle vise à donner à Amanus un ordre de grandeur réaliste par module et par priorité (**P0 / P1 / P2**) avant la phase de conception détaillée (Phase 2) et la levée des questions ouvertes.

---

## 1. Hypothèses de chiffrage

- **Unité** : Jour-Homme (JH) d'un profil développeur/consultant senior Odoo 19.
- **Périmètre inclus** : Analyse détaillée, paramétrage Odoo natif, développement Python/XML/OWL/QWeb, tests unitaires et fonctionnels du module, traductions FR/AR.
- **Hors périmètre de cette estimation** : Coût des licences Odoo Enterprise éventuelles, hébergement/infrastructure cloud, reprise de données clients historiques, support post-MEP.

---

## 2. Estimation par poste et par priorité (en Jours-Homme)

| Poste / Module | Config & Intégration | Dev P0 | Dev P1 | Dev P2 | Total Indicatif (JH) |
|---|---:|---:|---:|---:|---:|
| **Analyse détaillée & Conception (Phase 2)** | — | 8 | 4 | 2 | **14 JH** |
| **Préparation environnements (Dev, Test C/E, CI)** | 4 | — | — | — | **4 JH** |
| `amanus_livestock_core` (Fermes, enclos, espèces, sécurité, audit, alertes, RTL) | 4 | 14 | 8 | — | **26 JH** |
| `amanus_livestock_herd` (Cheptel, lots, individualisation, mouvements, pesées, inventaires) | — | 22 | 8 | 3 | **33 JH** |
| `amanus_livestock_feeding` (Aliments, rations, besoins, distributions, stocks, coûts) | 2 | 10 | 8 | 4 | **24 JH** |
| `amanus_livestock_health` (Fiches, vaccins, traitements, quarantaine, attente, mortalité) | 2 | 9 | 10 | 3 | **24 JH** |
| `amanus_livestock_reproduction` (Reproducteurs, saillies, IA, gestations, naissances, sevrage) | — | — | 18 | 5 | **23 JH** |
| `amanus_livestock_production` (Lait, viande, œufs, miel, laine, qualité, lots stock) | 2 | — | 16 | 5 | **23 JH** |
| `amanus_livestock_purchase` (Pont achats/cheptel, demandes/approbation, frais annexes) | 3 | 6 | 7 | 2 | **18 JH** |
| `amanus_livestock_sale` (Ventes indiv./lots/partielles/poids, pont sanitaire, livraisons) | 3 | 10 | 6 | 2 | **21 JH** |
| `amanus_livestock_finance` (Analytique, coût de revient, charges indirectes, budgets) | 4 | 4 | 18 | 8 | **34 JH** |
| `amanus_livestock_operations` (Personnel par ferme, tâches, équipements, maintenance) | 4 | — | 8 | 4 | **16 JH** |
| `amanus_livestock_reporting` (Dashboards profilés, PDF QWeb RTL, Excel, comparatifs) | 3 | 6 | 10 | 5 | **24 JH** |
| **Intégration transversale & Tests E2E / Sécurité / C&E** | — | 8 | 6 | 3 | **17 JH** |
| **Documentation, Recette & Transfert de compétences** | — | 6 | 4 | 2 | **12 JH** |
| **Déploiement & Mise en production** | 4 | — | — | — | **4 JH** |
| **TOTAL INDICATIF** | **35 JH** | **103 JH** | **131 JH** | **48 JH** | **317 JH** |

---

## 3. Synthèse par phase / priorité

| Périmètre | Charge indicative | Fourchette d'incertitude (± 15–20 %) |
|---|---:|---:|
| **V1 Socle + P0** (Config + Dev P0 + Intégration/Recette P0) | **~138 JH** | 115 – 165 JH |
| **V1 Étendue P1** (Modules techniques, production, analytique, RTL) | **~131 JH** | 105 – 155 JH |
| **Évolutions P2** (Budgets, campagnes, comparatifs avancés) | **~48 JH** | 40 – 58 JH |
| **Total global (P0 + P1 + P2)** | **~317 JH** | **260 – 378 JH** |

---

## 4. Principaux facteurs d'incertitude

1. **Moteur de coût de revient et répartition des charges indirectes (`amanus_livestock_finance`)** : la complexité varie fortement selon le nombre de clés de répartition, la gestion des individualisations rétroactives et le traitement comptable des mortalités.
2. **Qualité et format des rapports PDF/Excel et rendu RTL arabe** : le nombre exact de modèles de rapports officiels et la précision des maquettes demandées influencent directement la charge.
3. **Circuits d'approbation multi-niveaux** (demandes d'achat, opérations sensibles) : plus les règles conditionnelles sont nombreuses, plus la configuration/tests s'allongent.
4. **Arbitrage comptabilité générale Community vs Enterprise** (`FI004`).
