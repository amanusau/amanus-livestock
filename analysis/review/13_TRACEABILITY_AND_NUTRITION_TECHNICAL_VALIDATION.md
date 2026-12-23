# 13 — VALIDATION TECHNIQUE : TRAÇABILITÉ MULTI-LOTS, CALCUL NUTRITIONNEL, VERSIONING ET MULTI-FERMES

Ce document valide et corrige techniquement les points A à D en complément de [11_MRP_MANUFACTURING_INTEGRATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/11_MRP_MANUFACTURING_INTEGRATION.md) et [12_NUTRITION_FORMULATION_AND_TRACEABILITY.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/12_NUTRITION_FORMULATION_AND_TRACEABILITY.md), sur la base des modèles réels d'**Odoo 19.0**.

---

## A. Traçabilité multi-lots (Correction architecturale majeure)

### 1. Limite identifiée dans le document 12
Le document 12 proposait d'ajouter un champ `lot_id` (`Many2one` unique) sur `amanus.feed.distribution`. **Cette conception est insuffisante** : lorsqu'une distribution de 500 kg prélève 300 kg sur le `Lot A` et 200 kg sur le `Lot B` (règle FIFO/FEFO), un `Many2one` unique ne peut ni enregistrer les deux lots ni connaître la quantité exacte prélevée dans chacun.

### 2. Fonctionnement réel dans Odoo 19.0 (`stock`)
Vérifié dans `addons/stock/models/stock_move.py` et `stock_move_line.py` :
- `stock.move` porte `move_line_ids` (`One2many` → `stock.move.line`), `lot_ids` (`Many2many` calculé), `quantity` (`Float`), `picked` (`Boolean`) et `origin_returned_move_id` (`Many2one` → `stock.move`).
- `stock.move.line` porte `move_id`, `lot_id` (`Many2one` → `stock.lot`), `quantity` (`Float`) et `product_uom_id`.

### 3. Architecture recommandée (sans `Many2one` unique)

```
amanus.feed.distribution
 └── line_ids (amanus.feed.distribution.line : aliment, qté, animal/lot_line)
       ├── stock_move_id -> stock.move (sortie stock générée à la validation)
       │     └── move_line_ids -> stock.move.line (lot_id + quantity + product_uom_id)
       ├── return_move_ids -> stock.move (où origin_returned_move_id = stock_move_id)
       └── lot_ids (Many2many('stock.lot') calculé depuis stock_move_id.lot_ids)
```

- **Chaîne de traçabilité complète (MP → Cheptel)** :
  1. `stock.lot` (Lot MP) → `stock.move.line` (`raw_material_production_id` non vide) → `mrp.production` (OF).
  2. `mrp.production` → `move_finished_ids` → `stock.move.line.lot_id` (Lot d'aliment fini) + quantités produites.
  3. `stock.lot` (Lot d'aliment fini) → `stock.move.line` (mouvement de sortie dont `move_id` est lié à `amanus.feed.distribution.line.stock_move_id`) → quantité exacte prélevée dans ce lot.
  4. `amanus.feed.distribution` → `farm_id`, `lot_line_id` (`amanus.herd.lot.line`) et/ou `animal_id` (`amanus.animal`).
- **Distributions partielles** : si la quantité distribuée est inférieure à la demande, seul le `stock.move.line` réellement validé (`state = 'done'`) est pris en compte (la quantité non prélevée reste en stock ou en reliquat annulé).
- **Retours en stock** : un retour partiel ou total génère un mouvement inverse (`origin_returned_move_id = stock_move_id`). La **quantité nette consommée par lot** est calculée par différence :
  $$Q_{\text{nette}}(\text{lot}) = \sum Q_{\text{sortie}}(\text{lot}) - \sum Q_{\text{retour}}(\text{lot})$$
- **Rappels sanitaires (`amanus.alert`)** : un lot de MP rappelé remonte automatiquement tous les lots finis, bloque les stocks résiduels (`location` interne) et liste les exploitations, lots et animaux ayant $Q_{\text{nette}}(\text{lot}) > 0$.

---

## B. Moteur de calcul nutritionnel

### 1. Paramètres et unités de référence standardisés
Toutes les valeurs saisies sur `product.template` (matières premières et aliments) doivent être normalisées sur une **base de référence unique** (ex. par **1 kg de Matière Brute** ou par **1 kg de Matière Sèche** — recommandation : saisie en **base Matière Sèche (MS)** ou conversion automatique via le taux de MS).

| Paramètre | Unité de référence recommandée | Base de calcul |
|---|---|---|
| **Taux de Matière Sèche (MS)** | `%` (0 – 100 %) | $\text{MS} = 100\% - \text{Humidité}(\%)$ |
| **Taux d'humidité** | `%` (calculé ou saisi) | $\text{Humidité} = 100\% - \text{MS}(\%)$ |
| **Protéines brutes (PB)** | `g/kg MS` (ou `% MS`) | Base MS puis converti en base brute |
| **Énergie** | `UF/kg MS` (UFL/UFV) ou `MJ/kg MS` *(à paramétrer)* | Base MS |
| **Fibres (Cellulose brute / NDF)** | `g/kg MS` (ou `% MS`) | Base MS |
| **Matières grasses (MG)** | `g/kg MS` (ou `% MS`) | Base MS |
| **Calcium (Ca)** | `g/kg MS` | Base MS |
| **Phosphore (P)** | `g/kg MS` | Base MS |

### 2. Formules de calcul pondéré sur `mrp.bom`
Soit une nomenclature produisant une quantité brute totale $Q_{\text{fini}}$ (convertie en kg via `uom`) à partir de $n$ matières premières $i$ de quantités brutes $q_i$ (en kg) et de taux de matière sèche $\text{MS}_i \in [0, 1]$ :

1. **Matière sèche apportée par le composant $i$** : $\text{ms}_i = q_i \times \text{MS}_i$
2. **Matière sèche totale du mélange** : $\text{MS}_{\text{tot}} = \sum_{i=1}^n \text{ms}_i$
3. **Taux de MS de l'aliment fini** : $\text{MS}_{\text{fini}} = \frac{\text{MS}_{\text{tot}}}{\sum_{i=1}^n q_i}$ *(et $\text{Humidité}_{\text{fini}} = 1 - \text{MS}_{\text{fini}}$)*
4. **Teneur d'un nutriment $X$ (PB, Énergie, Fibres, MG, Ca, P) en base MS** :
   $$X_{\text{fini (MS)}} = \frac{\sum_{i=1}^n (\text{ms}_i \times X_{i\text{ (MS)}})}{\text{MS}_{\text{tot}}}$$
5. **Teneur du nutriment $X$ en base Matière Brute (MB)** :
   $$X_{\text{fini (MB)}} = X_{\text{fini (MS)}} \times \text{MS}_{\text{fini}}$$

### 3. Comportement en cas de données manquantes & garde-fous
- Si au moins un composant $i$ a un champ nutritionnel `False` (non renseigné, distinct de `0.0`) :
  - Ne **pas** assimiler `False` à `0` silencieusement (ce qui fausserait la moyenne vers le bas).
  - Calculer la couverture de données : `% de masse renseignée`. Afficher un bandeau d'avertissement : *« Calcul partiel (X % de la masse renseignée) — valeur indicative uniquement »*.
- **Distinction stricte** : toute formule non validée (`validation_state != 'validated'`) affiche un avertissement permanent : *« Calcul nutritionnel indicatif — ne constitue pas une recommandation zootechnique ou vétérinaire »*.

---

## C. Historique et versioning de `mrp.bom`

Pour garantir l'intégrité des recettes sans dépendre de `mrp_plm` (Enterprise) :
- **Unicité des versions** : contrainte SQL `_sql_constraints = [('unique_bom_version', 'unique(product_tmpl_id, product_id, farm_id, version_number, company_id)', ...)]`.
- **Dates d'application** : champs `effective_from` (`Date`) et `effective_to` (`Date`), avec contrôle de non-chevauchement entre versions actives d'un même article/ferme.
- **Conservation & Immuabilité** :
  - Les anciennes versions sont archivées (`active = False`) mais **jamais supprimées**.
  - Un OF validé/terminé (`mrp.production`) reste immuable (ses `move_raw_ids` et `bom_version` sont figés).
  - Toute tentative de modification des lignes (`bom_line_ids`) ou des quantités d'une `mrp.bom` déjà référencée par au moins un OF (`state in ('confirmed', 'progress', 'to_close', 'done')`) est **bloquée par `@api.constrains`**, invitant l'utilisateur à cliquer sur *« Créer nouvelle version »*.

---

## D. Cohérence multi-fermes

| Modèle | `company_id` | `farm_id` | `warehouse_id` / `location_id` | Règle d'accès (`ir.rule`) |
|---|---|---|---|---|
| `mrp.bom` | Obligatoire | **Optionnel** (vide = recette partagée entreprise ; renseigné = recette spécifique ferme) | `picking_type_id` optionnel | Visible si `farm_id == False` (partagée) OU `farm_id in user.allowed_farm_ids`. Modification des recettes partagées réservée au profil Direction / Admin. |
| `mrp.production` | Obligatoire | **Obligatoire** | Déduits automatiquement de `farm_id.warehouse_id` (cohérence forcée par `@api.constrains`) | Accès strictement limité à `farm_id in user.allowed_farm_ids`. |

---

## E. Impact sur l'architecture et l'estimation (17 à 25 JH)

- **Corrections à appliquer à la conception de `amanus_livestock_feeding_mrp`** :
  - Remplacer le `lot_id` (`Many2one`) prévu sur `amanus.feed.distribution` par le lien `stock_move_id` (`Many2one` → `stock.move`) + `lot_ids` (`Many2many` calculé) et calcul net sur `stock.move.line` (gérant multi-lots, distributions partielles et retours).
  - Ajouter les champs `dry_matter_pct`, `moisture_pct` et les nutriments en base MS sur `product.template`, ainsi que les contraintes d'unicité/immuabilité sur `mrp.bom`.
- **Risques principaux** : erreurs de conversion d'unités (kg vs tonne vs sac) dans les formules nutritionnelles ; saisie incomplète des taux de MS sur les fourrages/matières premières.
- **Impact sur l'estimation de 17 à 25 JH** :
  - Le remplacement du `Many2one` par le chaînage natif `stock.move` / `stock.move.line` + gestion retours/multi-lots ajoute **~1 à 2 JH**.
  - La normalisation Base MS / Base MB + gestion des valeurs manquantes ajoute **~1 JH**.
  - **Fourchette révisée pour `amanus_livestock_feeding_mrp` complet (P2)** : **19 à 28 JH** (indicatif, non contractuel).
