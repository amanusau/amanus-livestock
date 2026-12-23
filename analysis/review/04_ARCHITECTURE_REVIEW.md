# 04 — REVUE D'ARCHITECTURE (LOTS MIXTES & DÉPLOIEMENT)

Ce document corrige et précise deux axes structurants relevés lors de l'audit : la **modélisation des lots multi-espèces** (exigence CDC § 3.3) et la **stratégie multi-entreprises / déploiement**.

---

## 1. Modélisation des lots multi-espèces (Règle CDC § 3.3 conservée par défaut)

Le cahier des charges (§ 3.3) autorise un lot collectif contenant plusieurs espèces (ex. *60 ovins + 20 caprins*) tout en imposant un **suivi séparé des effectifs, poids, traitements et consommations par espèce**.

### Architecture retenue par défaut

```
amanus.herd.lot (Lot collectif)
 ├── reference, name, farm_id, enclosure_id, activity_type, state
 ├── total_headcount (calculé = somme des lignes)
 └── line_ids (One2many -> amanus.herd.lot.line)
       ├── line 1 : species_id = Ovin, breed_id, initial_qty = 60, current_qty = 60, avg_weight
       └── line 2 : species_id = Caprin, breed_id, initial_qty = 20, current_qty = 20, avg_weight

amanus.animal (Animal individuel)
 ├── internal_ref, official_id, species_id, breed_id, sex, birth_date, state
 ├── origin_lot_id -> amanus.herd.lot
 └── origin_lot_line_id -> amanus.herd.lot.line
```

### Règles de rattachement par opération
- **Pesées (`amanus.weighing`)** : rattachées soit à `animal_id`, soit à `lot_line_id` (et jamais uniquement à `lot_id` si le lot est multi-espèces), garantissant un GMQ et un poids moyen exacts par espèce.
- **Rations & Distributions (`amanus.ration.assignment`, `amanus.feed.distribution`)** : affectées soit à `animal_id`, soit à `lot_line_id` (ou un sous-groupe homogène), afin que la ration ovin et la ration caprin restent distinctes.
- **Santé (`amanus.health.intervention`, `amanus.treatment`)** : ciblent `animal_ids` ou `lot_line_ids` pour isoler les dosages, vaccins et délais d'attente par espèce.
- **Individualisation progressive & Ventes partielles** : décrémentent `current_qty` sur la `amanus.herd.lot.line` correspondante, avec contrainte `current_qty >= 0` et conservation de l'historique.

> **Alternative soumise à décision d'Amanus** : Si les exploitations cibles acceptent la contrainte opérationnelle « **1 lot = 1 espèce** » (avec possibilité de placer plusieurs lots d'espèces différentes dans un même enclos `amanus.enclosure`), le modèle `amanus.herd.lot.line` pourrait être fusionné dans `amanus.herd.lot`, simplifiant sensiblement l'ergonomie terrain. **Par défaut, l'architecture conserve les lots mixtes conformément au cahier des charges.**

---

## 2. Multi-entreprises et stratégie de déploiement

Le cahier des charges (§ 2.4, § 2.5, § 21.7) prévoit deux cas d'usage :
- Plusieurs **entreprises clientes indépendantes** (isolation stricte).
- Plusieurs **exploitations (fermes)** au sein d'une même entreprise (vision consolidée Direction vs accès cloisonné par ferme).

### Comparaison des deux architectures de déploiement

| Critère | Option A : 1 base PostgreSQL dédiée par client | Option B : Base mutualisée multi-entreprises (`res.company`) |
|---|---|---|
| **Isolation des données** | **Physique** (bases séparées). Risque nul de fuite inter-clients par erreur de `ir.rule`. | **Logique** (`company_id` + `ir.rule`). Exige des tests de sécurité rigoureux sur chaque modèle et rapport. |
| **Sécurité & Confidentialité** | Maximale. Un client ne peut jamais voir les partenaires, articles ou journaux d'un autre client. | Risque de partage accidentel de `res.partner` ou `product.template` si `company_id` est laissé vide. |
| **Sauvegarde & Restauration** | Granulaire par client (restauration d'un client sans impacter les autres). | Globale uniquement (restaurer un client impacte tous les autres clients de la base). |
| **Évolutivité & Performance** | Montée en charge horizontale facile (migration d'un gros client vers un serveur dédié). | Risque d'effet « voisin bruyant » si une grosse exploitation sature la base partagée. |
| **Maintenance & Mises à jour** | Plus d'opérations à automatiser (scripts de mise à jour sur N bases), mais déploiements progressifs possibles. | Mise à jour unique, mais risque de régression simultanée pour tous les clients. |
| **Multi-sociétés pour un même groupe** | Un groupe client ayant plusieurs filiales utilise le multi-sociétés natif **dans sa propre base dédiée**. | Toutes les sociétés (clients différents) cohabitent dans la même base. |

### Recommandation technique (non décisionnaire)
- Pour un produit SaaS/ERP commercialisé auprès de **clients indépendants distincts**, **l'Option A (1 base PostgreSQL par entreprise/groupe client)** est fortement recommandée pour la sécurité, la conformité et la réversibilité des sauvegardes, tout en conservant `company_id` sur tous les modèles pour permettre à un groupe client de gérer plusieurs filiales dans sa base.
- **Cette recommandation reste soumise à l'arbitrage d'Amanus** selon son modèle d'hébergement et d'exploitation cible.
