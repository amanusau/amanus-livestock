# 08 — REVUE ET RECONCILIATION DE L'ESTIMATION (269 JH vs 317 JH)

> **Avertissement** : Cette estimation reste **strictement indicative et non contractuelle**. Elle réconcilie les chiffres du document [09 — ESTIMATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/09%20%E2%80%94%20ESTIMATION.md) et corrige l'imputation des charges de configuration/intégration entre P0 et P1.

---

## 1. Explication de l'écart entre 269 JH et 317 JH

L'écart de **48 JH** entre **269 JH** et **317 JH** correspond exactement au périmètre **P2 (Évolutions futures)** :

$$\text{V1 Complète (P0 + P1)} = 35\text{ JH (Config/Intég.)} + 103\text{ JH (Dev P0)} + 131\text{ JH (Dev P1)} = \mathbf{269\text{ JH}}$$

$$\text{Total Global (P0 + P1 + P2)} = 269\text{ JH (V1)} + 48\text{ JH (Dev P2)} = \mathbf{317\text{ JH}}$$

### Anomalie corrigée par rapport à `09 — ESTIMATION.md`
Dans le § 3 de `09 — ESTIMATION.md`, les **35 JH** de « Configuration & Intégration » avaient été imputés en totalité sur la V1.0 (P0), portant artificiellement P0 à 138 JH. En ventilant réellement ces 35 JH selon les modules concernés, on obtient **22 JH** pour P0 et **13 JH** pour P1 :

---

## 2. Tableau réconcilié par module et par phase (en Jours-Homme)

| Poste / Module | Config & Intég. P0 | Dev P0 | **Total P0 (V1.0)** | Config & Intég. P1 | Dev P1 | **Total P1 (V1.1)** | **Total V1 (P0+P1)** | Dev P2 | **Total Global** |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Analyse détaillée & Conception | — | 8 | **8** | — | 4 | **4** | **12** | 2 | **14** |
| Préparation environnements & CI | 4 | — | **4** | — | — | **0** | **4** | — | **4** |
| `amanus_livestock_core` | 4 | 14 | **18** | — | 8 | **8** | **26** | — | **26** |
| `amanus_livestock_herd` | — | 22 | **22** | — | 8 | **8** | **30** | 3 | **33** |
| `amanus_livestock_feeding` | 2 | 10 | **12** | — | 8 | **8** | **20** | 4 | **24** |
| `amanus_livestock_health` | 2 | 9 | **11** | — | 10 | **10** | **21** | 3 | **24** |
| `amanus_livestock_reproduction` | — | — | **0** | — | 18 | **18** | **18** | 5 | **23** |
| `amanus_livestock_production` | — | — | **0** | 2 | 16 | **18** | **18** | 5 | **23** |
| `amanus_livestock_purchase` | 2 | 6 | **8** | 1 | 7 | **8** | **16** | 2 | **18** |
| `amanus_livestock_sale` | 2 | 10 | **12** | 1 | 6 | **7** | **19** | 2 | **21** |
| `amanus_livestock_finance` | 1 | 4 | **5** | 3 | 18 | **21** | **26** | 8 | **34** |
| `amanus_livestock_operations` | — | — | **0** | 4 | 8 | **12** | **12** | 4 | **16** |
| `amanus_livestock_reporting` | 1 | 6 | **7** | 2 | 10 | **12** | **19** | 5 | **24** |
| Intégration E2E, Sécurité & C/E | — | 8 | **8** | — | 6 | **6** | **14** | 3 | **17** |
| Documentation, Recette & Transfert | — | 6 | **6** | — | 4 | **4** | **10** | 2 | **12** |
| Déploiement & Mise en production | 4 | — | **4** | — | — | **0** | **4** | — | **4** |
| **TOTAL (JH)** | **22** | **103** | **125** | **13** | **131** | **144** | **269** | **48** | **317** |

---

## 3. Synthèse des fourchettes d'incertitude

| Palier | Charge nominale | Fourchette (± 15–20 %) | Contenu principal |
|---|---:|---:|---|
| **V1.0 (P0)** | **125 JH** | 105 – 150 JH | Socle, fermes/sécurité, cheptel, achats/ventes, alim/santé P0, finance P0, dashboard P0. |
| **V1.1 (P1)** | **144 JH** | 120 – 170 JH | Reproduction, production/qualité, quarantaines/attente, coût de revient analytique, opérations, RTL/PDF/Excel. |
| **Sous-total V1 (P0 + P1)** | **269 JH** | **225 – 320 JH** | **Périmètre complet V1 opérationnelle + étendue.** |
| **V2 (P2)** | **48 JH** | 40 – 58 JH | Budgets, campagnes comparatives, analyses avancées. |
| **Total Global** | **317 JH** | **265 – 378 JH** | **Vision produit complète (P0 + P1 + P2).** |

---

## 4. Hypothèses et facteurs de variation

- Chiffrage basé sur un développeur/architecte Odoo 19 senior (productivité standard hors blocages d'arbitrage).
- **Facteurs pouvant augmenter la charge (+15 à +30 %)** : maintien des lots mixtes multi-espèces avec coûts/rations par espèce (déjà intégré en nominal mais complexe en recette), nombre élevé de maquettes PDF QWeb RTL sur mesure, valorisation comptable générale automatique des naissances/mortalités.
- **Facteurs pouvant réduire la charge (-10 à -15 %)** : adoption de la règle simplifiée « 1 lot = 1 espèce », standardisation des rapports PDF sur 4–5 gabarits communs.
