# 12 — COMPLÉMENT D'AUDIT : FORMULATION NUTRITIONNELLE, HISTORIQUE, TRAÇABILITÉ ET MULTI-FERMES

Ce document complète [11_MRP_MANUFACTURING_INTEGRATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/11_MRP_MANUFACTURING_INTEGRATION.md) sur les 4 axes demandés, sur la base des sources réelles d'**Odoo 19.0 Community**.

---

## 1. Formulation nutritionnelle

### 1.1. Ce qu'Odoo 19 Community fournit nativement
- **Rien nativement** : `product.template` et `mrp.bom` ne gèrent ni les valeurs nutritionnelles (protéines, énergie, fibres, calcium, phosphore, matières grasses) ni les besoins nutritionnels zootechniques par espèce/catégorie.

### 1.2. Extension Amanus nécessaire
1. **Profil nutritionnel des matières premières et aliments (`product.template`)** :
   - Ajout des paramètres analytiques pour 100 % ou par kg de matière sèche / brut :
     - Protéines brutes (% ou g/kg), Énergie (UF/kg ou MJ/kg), Fibres brutes / NDF (%), Matières grasses (%), Calcium (g/kg), Phosphore (g/kg), Matière sèche (%).
2. **Calcul automatique de la composition de l'aliment fini (`mrp.bom`)** :
   - Calcul pondéré automatique à partir des lignes `mrp.bom.line` :
     $$\text{Teneur}_{\text{fini}} = \frac{\sum (\text{Qté}_i \times \text{Teneur}_i)}{\text{Qté}_{\text{fini}}}$$
   - Prise en compte des unités de mesure (`uom`) et alerte si une matière première n'a pas de profil nutritionnel renseigné (évitant un calcul trompeur).
3. **Référentiel des besoins nutritionnels & comparaison (`amanus.nutrition.standard`)** :
   - Table paramétrable par **espèce**, **catégorie animale** et **stade physiologique** (entretien, croissance, engraissement, gestation, lactation) définissant des plages cibles (min / optimal / max).
   - Comparaison indicative entre la composition calculée de la `mrp.bom` (et/ou de la `amanus.ration`) et les besoins cibles, avec indicateur visuel d'écart.
4. **Distinction obligatoire : Calcul indicatif vs Validation zootechnique** :
   - Conformément au cahier des charges (§ 4.4 : *"Le logiciel ne devra pas présenter des formules nutritionnelles non validées comme des recommandations vétérinaires ou zootechniques"*), chaque `mrp.bom` alimentaire doit distinguer :
     - Statut `indicative` (*Calcul indicatif non validé*).
     - Statut `validated` (*Formule validée zootechniquement* avec `validated_by`, `validation_date`, justificatif).

### 1.3. Modèles, dépendances, priorité et estimation
- **Modèles** : `product.template`, `mrp.bom`, `amanus.nutrition.standard` (nouveau).
- **Dépendances** : `amanus_livestock_feeding_mrp` (ou `amanus_livestock_feeding` pour les valeurs sur aliments achetés).
- **Priorité** : **P2** (évolution métier avancée ; les champs de base sur aliments existent déjà en P0 dans `AL001`).
- **Estimation indicative** : **4 à 6 JH**.

---

## 2. Historique des recettes et immuabilité des OF

### 2.1. Ce qu'Odoo 19 Community fournit nativement
- **Immuabilité des OF passés** : Dans Odoo 19.0 (`addons/mrp/models/mrp_production.py`), les mouvements de composants (`move_raw_ids`) sont copiés dans `stock.move` lors de la création/confirmation de l'OF. **Modifier une `mrp.bom` ne modifie donc pas rétroactivement les OF déjà lancés ou terminés.**
- **Limites natives** : Dans `addons/mrp/models/mrp_bom.py`, `mrp.bom` possède uniquement `active = fields.Boolean('Active', default=True)`. **Il n'y a ni numéro de version, ni date d'application, ni historique structuré des recettes** (`mrp_plm` est exclusivement Enterprise).

### 2.2. Extension Amanus nécessaire
- **Versioning léger sur `mrp.bom`** :
  - Champs : `version_number`, `effective_date`, `superseded_by_id`, `change_reason`, `previous_bom_id`.
  - Action *« Créer une nouvelle version »* qui archive l'ancienne `mrp.bom` (`active = False`), incrémente la version et conserve le lien de filiation.
- **Snapshot sur `mrp.production`** :
  - Enregistrement de `bom_version` et d'un instantané figé des valeurs nutritionnelles de la recette au moment de la validation de l'OF.
  - Interdiction par contrainte (`@api.constrains`) de modifier les lignes d'une `mrp.bom` déjà utilisée par au moins un OF validé (obligeant à créer une nouvelle version).

### 2.3. Modèles, dépendances, priorité et estimation
- **Modèles** : `mrp.bom`, `mrp.production`.
- **Dépendances** : `amanus_livestock_feeding_mrp`.
- **Priorité** : **P2** (P1 si fabrication retenue dès V1.1).
- **Estimation indicative** : **2 à 3 JH**.

---

## 3. Traçabilité amont / aval et rappels

### 3.1. Ce qu'Odoo 19 Community fournit nativement
- **Traçabilité stock et fabrication native (`addons/stock/report/stock_traceability.py`)** :
  - Odoo 19 Community intègre nativement le rapport de traçabilité amont/aval sur `stock.lot` :
    - Identification du lot d'aliment fini produit (`lot_producing_ids` sur `mrp.production`).
    - Liaison avec les lots de matières premières consommés (`move_raw_ids` → `move_line_ids.lot_id`).
    - **Recherche inverse native** : depuis la fiche d'un lot de matière première (`stock.lot`), le bouton *Traçabilité* permet déjà de retrouver tous les OF et lots d'aliments finis fabriqués à partir de ce lot.
- **Limites natives** :
  - La traçabilité native s'arrête au mouvement de sortie de stock (`stock.picking`) lors de la distribution. Elle ne remonte pas jusqu'aux **lots d'animaux (`amanus.herd.lot`) ou animaux individuels (`amanus.animal`)** ayant consommé l'aliment, et ne génère pas d'alerte de rappel sanitaire/alimentaire.

### 3.2. Extension Amanus nécessaire
1. **Chaînage Lot aliment fini → Distribution → Cheptel** :
   - Ajouter `lot_id` (`stock.lot`) sur les lignes de `amanus.feed.distribution` (et sur les `stock.move` générés).
   - Vue « Traçabilité / Rappel lot MP » : à partir d'un lot de matière première (ou d'aliment fini), lister en un clic :
     - Tous les OF et lots d'aliments finis impactés.
     - Les stocks résiduels encore en magasin (à bloquer).
     - Les distributions effectuées, les exploitations, les lots d'animaux et les animaux individuels exposés.
2. **Alertes et rappels (`amanus.alert`)** :
   - Assistant « Déclarer un rappel / blocage lot » mettant en quarantaine le lot de stock concerné et générant une alerte prioritaire vers les responsables d'exploitation et vétérinaires concernés.

### 3.3. Modèles, dépendances, priorité et estimation
- **Modèles** : `stock.lot`, `mrp.production`, `amanus.feed.distribution`, `amanus.alert`.
- **Dépendances** : `amanus_livestock_feeding_mrp`, `amanus_livestock_core` (`amanus.alert`).
- **Priorité** : **P2** (la traçabilité stock/OF de base est déjà **FIT/native** dès activation de `mrp`).
- **Estimation indicative** : **3 à 4 JH**.

---

## 4. Multi-fermes, approvisionnements multiples et valorisation

### 4.1. Ce qu'Odoo 19 Community fournit nativement
- **Multi-entreprises & Entrepôts (`stock`, `mrp`)** :
  - `mrp.bom` et `mrp.production` portent `company_id`, `picking_type_id`, `location_src_id` (magasin MP) et `location_dest_id` (magasin aliments finis).
  - Les achats auprès de différents fournisseurs à des prix différents sont gérés nativement par `purchase` et valorisés par `stock_account` (CUMP / FIFO) + `stock_landed_costs`.
  - `mrp_account` calcule le coût réel du produit fini (`_cal_price()` = somme des `move.value` des MP réellement consommées + `extra_cost` pour frais indirects/broyage).
- **Limites natives** :
  - Pas de champ `farm_id` ni de règles `ir.rule` par exploitation sur `mrp.bom` et `mrp.production`.

### 4.2. Extension Amanus nécessaire
- **Cohérence `company_id` ↔ `farm_id` ↔ `warehouse_id` ↔ `location_id`** :
  - Ajouter `farm_id` sur `mrp.bom` (optionnel si recette groupe partagée, ou spécifique à une ferme) et **obligatoire** sur `mrp.production`.
  - Déduire automatiquement `picking_type_id`, `location_src_id` et `location_dest_id` depuis l'entrepôt rattaché à `farm_id` (`amanus.farm.warehouse_id`).
  - Règles `ir.rule` basées sur `user.allowed_farm_ids` sur `mrp.production` (et visibilité contrôlée sur `mrp.bom`).
- **Valorisation des pertes et frais indirects** :
  - Utiliser `stock.scrap` (pertes MP/produits finis) et `extra_cost` (`mrp_account`) pour intégrer énergie/broyage dans le coût unitaire de l'aliment fini, sans aucune double comptabilisation lors de la distribution (voir [11_MRP_MANUFACTURING_INTEGRATION.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/review/11_MRP_MANUFACTURING_INTEGRATION.md) § 5).

### 4.3. Modèles, dépendances, priorité et estimation
- **Modèles** : `mrp.bom`, `mrp.production`, `amanus.farm`.
- **Dépendances** : `amanus_livestock_feeding_mrp`, `mrp_account`, `stock_landed_costs`.
- **Priorité** : **P2** (indispensable dès que `amanus_livestock_feeding_mrp` est activé).
- **Estimation indicative** : **2 à 3 JH** (déjà partiellement inclus dans les 8–12 JH du module pont).

---

## 5. Synthèse des impacts sur `amanus_livestock_feeding_mrp`

| Fonctionnalité | Couverture Odoo 19 | Extension Amanus | Priorité | Charge indicative |
|---|---|---|---|---:|
| Base pont `feeding` ↔ `mrp` + multi-fermes (`farm_id`, `ir.rule`, valorisation) | `mrp`, `mrp_account`, `stock_landed_costs` | `amanus_livestock_feeding_mrp` (socle) | P2 | 8 – 12 JH *(étude 11)* |
| **1. Formulation nutritionnelle** (profils MP, calcul auto, standards, validation) | Aucune | Extension `product.template`, `mrp.bom`, `amanus.nutrition.standard` | P2 | + 4 – 6 JH |
| **2. Historique & versioning recettes** (verrouillage BoM utilisée, versions) | `active` + copie `move_raw_ids` | Champs version/date/motif sur `mrp.bom` + contrainte immuabilité | P2 | + 2 – 3 JH |
| **3. Traçabilité étendue cheptel & rappels** | `stock_traceability.py` (MP ↔ OF ↔ lot fini) | Lien `lot_id` sur `amanus.feed.distribution` + assistant rappel `amanus.alert` | P2 | + 3 – 4 JH |
| **TOTAL MODULE FABRICATION COMPLET** | — | **`amanus_livestock_feeding_mrp`** | **P2** | **17 – 25 JH** |

### Recommandation d'architecture finale
- Conserver **`amanus_livestock_feeding_mrp`** comme un **module optionnel unique** (activé uniquement pour les clients fabricants d'aliments), structuré en sous-composants propres (ou activable par options dans `res.config.settings` : *Formulation nutritionnelle*, *Versioning*, *Rappels sanitaires*).
- **Aucune modification requise sur `amanus_livestock_core` ni `amanus_livestock_herd`**. Seul `amanus_livestock_feeding` prévoira dès sa conception le champ optionnel `lot_id` (`stock.lot`) sur `amanus.feed.distribution` pour faciliter la traçabilité aval.
