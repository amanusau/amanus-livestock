# D2.2 — MODÈLE CONCEPTUEL ET LOGIQUE DE DONNÉES (MCD / MLD)

Ce document formalise le modèle de données complet d'**Amanus Livestock** sur **Odoo 19 Community**, en respectant la décision confirmée **`Q-01` (`DEC-03`)** sur les lots mixtes multi-espèces (`amanus.herd.lot` + `amanus.herd.lot.line`), l'isolation `company_id` / `farm_id` (`Q-02`), et la traçabilité multi-lots (`DEC-09`).

---

## 1. Diagramme Entité-Relation (Socle, Cheptel, Alimentation, Santé, Finance)

```mermaid
erDiagram
    RES_COMPANY ||--o{ AMANUS_FARM : "possède"
    AMANUS_FARM ||--o{ AMANUS_ENCLOSURE : "contient"
    AMANUS_FARM }o--|| STOCK_WAREHOUSE : "lié à"
    AMANUS_SPECIES ||--o{ AMANUS_BREED : "comprend"

    AMANUS_FARM ||--o{ AMANUS_HERD_LOT : "héberge"
    AMANUS_ENCLOSURE ||--o{ AMANUS_HERD_LOT : "localise"
    AMANUS_HERD_LOT ||--|{ AMANUS_HERD_LOT_LINE : "détaille par espèce"
    AMANUS_SPECIES ||--o{ AMANUS_HERD_LOT_LINE : "type"

    AMANUS_HERD_LOT_LINE ||--o{ AMANUS_ANIMAL : "individualise"
    AMANUS_FARM ||--o{ AMANUS_ANIMAL : "rattache"
    AMANUS_ENCLOSURE ||--o{ AMANUS_ANIMAL : "localise"
    AMANUS_ANIMAL ||--o{ AMANUS_ANIMAL : "père / mère"

    AMANUS_ANIMAL ||--o{ AMANUS_WEIGHING : "pesée indiv."
    AMANUS_HERD_LOT_LINE ||--o{ AMANUS_WEIGHING : "pesée coll."

    AMANUS_RATION ||--o{ AMANUS_RATION_LINE : "compose"
    AMANUS_RATION ||--o{ AMANUS_RATION_ASSIGNMENT : "affecte"
    AMANUS_ANIMAL ||--o{ AMANUS_RATION_ASSIGNMENT : "reçoit"
    AMANUS_HERD_LOT_LINE ||--o{ AMANUS_RATION_ASSIGNMENT : "reçoit"

    AMANUS_FEED_DISTRIBUTION ||--|{ AMANUS_FEED_DISTRIBUTION_LINE : "contient"
    AMANUS_FEED_DISTRIBUTION_LINE }o--|| STOCK_MOVE : "sortie stock"
    STOCK_MOVE ||--|{ STOCK_MOVE_LINE : "détaille lots"

    AMANUS_TREATMENT }o--o{ AMANUS_ANIMAL : "soigne"
    AMANUS_TREATMENT }o--o{ AMANUS_HERD_LOT_LINE : "soigne"
    AMANUS_TREATMENT ||--o{ AMANUS_WITHDRAWAL_PERIOD : "déclenche"
    AMANUS_TREATMENT }o--o| STOCK_MOVE : "consomme médicament"

    AMANUS_ANIMAL ||--o{ AMANUS_COST_ENTRY : "impute"
    AMANUS_HERD_LOT_LINE ||--o{ AMANUS_COST_ENTRY : "impute"
    AMANUS_COST_ENTRY }o--o| ACCOUNT_ANALYTIC_LINE : "lié à"
```

---

## 2. Catalogue complet des modèles, champs, cardinalités et contraintes

### 2.1. Socle (`amanus_livestock_core`)

| Modèle | Champs principaux & Types | Relations / Cardinalités | Contraintes SQL / Python & Index |
|---|---|---|---|
| `amanus.farm` | `code` (Char, req), `name` (Char, req), `company_id` (M2o, req), `warehouse_id` (M2o `stock.warehouse`, req), `manager_id` (M2o `res.users`), `species_ids` (M2m), `active` (Bool, def True) | `res.company` (N:1), `stock.warehouse` (N:1), `amanus.enclosure` (1:N) | SQL: `unique(code, company_id)`. Index sur `company_id`, `active`. |
| `amanus.enclosure` | `code` (Char, req), `name` (Char, req), `farm_id` (M2o, req), `company_id` (M2o related stored), `enclosure_type` (Sel), `max_capacity` (Int), `current_occupancy` (Int compute), `allowed_species_ids` (M2m), `stock_location_id` (M2o), `active` (Bool) | `amanus.farm` (N:1), `amanus.animal` (1:N), `amanus.herd.lot` (1:N) | SQL: `unique(code, farm_id)`, `CHECK(max_capacity >= 0)`. Index sur `farm_id`. |
| `amanus.species` | `code` (Char, req), `name` (Char, req, translate=True), `gestation_days_min/avg/max` (Int), `tracking_mode` (Sel), `active` (Bool) | `amanus.breed` (1:N) | SQL: `unique(code)`. |
| `amanus.breed` | `code` (Char), `name` (Char, req, translate=True), `species_id` (M2o, req), `active` (Bool) | `amanus.species` (N:1) | SQL: `unique(name, species_id)`. |
| `amanus.audit.log` | `user_id` (M2o), `company_id` (M2o), `farm_id` (M2o), `model_name` (Char), `res_id` (Int), `operation_type` (Sel), `old_value` (Text), `new_value` (Text), `reason` (Text) | Référence logique `(model_name, res_id)` | Python: `unlink()` et `write()` bloqués (immuable). Index sur `(model_name, res_id)`, `farm_id`, `create_date`. |
| `amanus.alert` *(P1)* | `title` (Char), `alert_type` (Sel), `priority` (Sel), `company_id` (M2o), `farm_id` (M2o), `res_model` (Char), `res_id` (Int), `assigned_user_id` (M2o), `state` (Sel: `new`/`in_progress`/`done`/`ignored`) | `amanus.farm` (N:1), `res.users` (N:1) | Index sur `(state, farm_id, assigned_user_id)`. |

### 2.2. Cheptel (`amanus_livestock_herd`)

| Modèle | Champs principaux & Types | Relations / Cardinalités | Contraintes SQL / Python & Index |
|---|---|---|---|
| `amanus.herd.lot` | `reference` (Char, req, readonly), `name` (Char, req), `company_id` (M2o, req), `farm_id` (M2o, req), `enclosure_id` (M2o, req), `activity_type` (Sel), `responsible_id` (M2o), `constitution_date` (Date), `state` (Sel: `draft`/`active`/`closed`), `total_headcount` (Int compute stored), `active` (Bool) | `amanus.farm` (N:1), `amanus.enclosure` (N:1), `amanus.herd.lot.line` (1:N) | SQL: `unique(reference, company_id)`. Index sur `(company_id, farm_id, state)`. |
| `amanus.herd.lot.line` | `lot_id` (M2o, req, ondelete=cascade), `company_id` (M2o related stored), `farm_id` (M2o related stored), `species_id` (M2o, req), `breed_id` (M2o), `initial_qty` (Int, req), `current_qty` (Int, req), `avg_weight_kg` (Float), `accumulated_cost` (Monetary compute) | `amanus.herd.lot` (N:1), `amanus.species` (N:1), `amanus.animal` (1:N via `origin_lot_line_id`) | SQL: `unique(lot_id, species_id, breed_id)`, `CHECK(initial_qty >= 0)`, `CHECK(current_qty >= 0)`. Index sur `(lot_id, species_id)`, `farm_id`. |
| `amanus.animal` | `internal_ref` (Char, req), `official_ear_tag` (Char), `secondary_tag` (Char), `barcode` (Char), `company_id` (M2o, req), `farm_id` (M2o, req), `enclosure_id` (M2o), `species_id` (M2o, req), `breed_id` (M2o), `sex` (Sel, req), `birth_date` (Date), `birth_date_estimated` (Bool), `origin` (Sel), `entry_date` (Date), `initial_weight_kg` (Float), `current_weight_kg` (Float compute), `origin_lot_id` (M2o), `origin_lot_line_id` (M2o), `father_id` (M2o `amanus.animal`), `mother_id` (M2o `amanus.animal`), `state` (Sel: `planned`/`in_stock`/`quarantine`/`sold`/`transferred`/`deceased`/`culled`/`missing`), `repro_status` (Sel P1), `active` (Bool) | `amanus.herd.lot.line` (N:1), `amanus.animal` (`father_id`/`mother_id` N:1), `amanus.farm` (N:1) | SQL: `unique(internal_ref, company_id)`, `unique(official_ear_tag, species_id, company_id)` *(si non NULL)*. Python: `father_id != id`, `mother_id != id`, `species_id` cohérent avec parents et `origin_lot_line_id`. Index sur `(company_id, farm_id, state)`, `species_id`, `official_ear_tag`, `barcode`. |
| `amanus.animal.move` | `reference` (Char), `move_type` (Sel), `date` (Datetime, req), `company_id` (M2o), `animal_id` (M2o), `lot_line_id` (M2o), `qty` (Int, req), `src_farm_id` (M2o), `src_enclosure_id` (M2o), `dest_farm_id` (M2o), `dest_enclosure_id` (M2o), `responsible_id` (M2o), `reason` (Char), `state` (Sel: `draft`/`done`/`cancelled`) | `amanus.animal` (N:1), `amanus.herd.lot.line` (N:1) | Python: XOR obligatoire entre `animal_id` (avec `qty=1`) et `lot_line_id` (avec `qty >= 1`). Index sur `(date, move_type)`, `animal_id`, `lot_line_id`. |
| `amanus.weighing` | `date` (Date, req), `company_id` (M2o), `farm_id` (M2o), `animal_id` (M2o), `lot_line_id` (M2o), `weight_kg` (Float, req), `weighing_type` (Sel), `gmq_kg_day` (Float compute P1), `responsible_id` (M2o) | `amanus.animal` (N:1), `amanus.herd.lot.line` (N:1) | SQL: `CHECK(weight_kg > 0)`. Python: XOR `animal_id` / `lot_line_id`. Index sur `(animal_id, date)`, `(lot_line_id, date)`. |
| `amanus.herd.inventory` & `.line` | `reference`, `date`, `farm_id`, `enclosure_id`, `state` (`draft`/`validated`/`cancelled`) ; ligne : `lot_line_id`, `species_id`, `theoretical_qty`, `counted_qty`, `diff_qty`, `reason` | `amanus.herd.inventory` 1:N `.line` → `amanus.herd.lot.line` | SQL: `CHECK(counted_qty >= 0)`. |

### 2.3. Alimentation, Santé, Reproduction, Production, Achats/Ventes, Finance

| Modèle | Liens structurants clés | Contraintes & Index |
|---|---|---|
| `amanus.ration` & `.line` | `species_id` (N:1), `line_ids` (1:N `product.product`, `qty_per_head_day`, `uom_id`) | `CHECK(qty_per_head_day > 0)`. |
| `amanus.ration.assignment` | `ration_id` (N:1), `animal_id` ou `lot_line_id` (XOR), `date_start`, `date_end` | Python: pas de chevauchement actif sur un même animal / `lot_line_id`. |
| `amanus.feed.distribution` & `.line` | En-tête : `farm_id`, `date`, `animal_id` ou `lot_line_id`, `state`. Ligne : `product_id`, `theoretical_qty`, `distributed_qty`, `consumed_qty`, `stock_move_id` (1:1 `stock.move`), `lot_ids` (M2m compute via `stock_move_id.lot_ids`) | `CHECK(distributed_qty >= 0)`. Index sur `(farm_id, date, state)`, `stock_move_id`. |
| `amanus.health.intervention` & `amanus.treatment` | `farm_id`, `animal_ids` (M2m), `lot_line_ids` (M2m), `medicament_id` (`product.product`), `stock_move_id` (`stock.move`), `state` | Au moins un animal ou une `lot_line` requis. |
| `amanus.quarantine` & `amanus.withdrawal.period` *(P1)* | `quarantine` : `animal_ids`/`lot_line_ids`, `quarantine_enclosure_id`, `state`. `withdrawal.period` : `treatment_id`, `target_type`, `date_start`, `date_end`, `active_restriction` | Index sur `(date_end, active_restriction)`. |
| `amanus.breeding`, `amanus.gestation`, `amanus.birth`, `amanus.weaning` *(P1)* | `female_id`/`male_id` (`amanus.animal`), `breeding_id` (1:1 `gestation`), `birth_id` (1:N nouveau-nés `amanus.animal`) | Python: `female_id.sex == 'female'`, `male_id.sex == 'male'`, même `species_id`. |
| `amanus.production` & `amanus.quality.check` *(P1)* | `production_type_id`, `farm_id`, `animal_id` ou `lot_line_id`, `quality_state`, `stock_move_id`, `produced_lot_id` (`stock.lot`) | Index sur `(farm_id, date, quality_state)`. |
| Extensions `purchase.order` / `sale.order` / `stock.picking` | `farm_id` (M2o `amanus.farm`), `sale.order.line` (`animal_ids` M2m, `herd_lot_line_id` M2o, `sold_qty`, `pricing_mode`, `actual_weight_kg`) | Index sur `farm_id`. Contrainte : `sold_qty <= herd_lot_line_id.current_qty`. |
| `amanus.cost.entry` & `amanus.indirect.cost.allocation` *(P1)* | `company_id`, `farm_id`, `species_id`, `animal_id`, `lot_line_id`, `cost_nature`, `amount`, `analytic_line_id` (`account.analytic.line`) | Index sur `(farm_id, animal_id, cost_nature)`, `(farm_id, lot_line_id, cost_nature)`. |

---

## 3. Règles d'archivage et d'intégrité multi-company / multi-farm

- **Archivage (`active = False`)** : les fiches `amanus.farm`, `amanus.enclosure`, `amanus.species`, `amanus.breed`, `amanus.animal`, `amanus.herd.lot` sont archivées plutôt que supprimées dès qu'elles ont au moins un mouvement, traitement ou écriture financière liée (`ondelete='restrict'` sur les clés étrangères critiques).
- **Cohérence `company_id` / `farm_id`** : contrainte Python sur tous les modèles transactionnels vérifiant `record.farm_id.company_id == record.company_id` et `record.enclosure_id.farm_id == record.farm_id`.
