# 11 — ÉTUDE D'INTÉGRATION DU MODULE FABRICATION ODOO 19 (`mrp`) POUR AMANUS LIVESTOCK

**Objet** : Évaluer l'intégration du module standard Odoo 19 `mrp` (Fabrication) pour permettre aux exploitations d'élevage de fabriquer leurs propres aliments composés à partir de matières premières, tout en préservant une séparation stricte entre **nomenclature de fabrication (`mrp.bom`)** et **ration animale (`amanus.ration`)**.

---

## 1. Vérification technique de `mrp` dans Odoo 19 Community (branche `19.0`)

Toutes les informations ci-dessous ont été vérifiées directement dans les sources officielles `odoo/odoo` (branche **`19.0`**).

### 1.1. Manifests et licences vérifiés

| Module | Édition | Chemin exact (`odoo/odoo` 19.0) | Licence | `depends` directs | Dépendances transitives notables |
|---|---|---|---|---|---|
| **`mrp`** | **Community** | `addons/mrp/__manifest__.py` | `LGPL-3` | `['product', 'stock', 'resource']` | `base`, `web`, `uom`, `barcodes_gs1_nomenclature`, `digest` |
| **`mrp_account`** | **Community** | `addons/mrp_account/__manifest__.py` | `LGPL-3` | `['mrp', 'stock_account']` | `account`, `analytic`, `stock` |
| **`resource`** | **Community** | `addons/resource/__manifest__.py` | `LGPL-3` | `['base', 'web']` | — |

### 1.2. Fonctionnalités réellement disponibles en Community (`mrp` + `mrp_account`)

- **Nomenclatures (`mrp.bom` — `addons/mrp/models/mrp_bom.py`)** :
  - Types vérifiés : `('normal', 'Manufacture this product')` (Fabrication) et `('phantom', 'Kit')` (Kit).
  - Champs clés : `product_tmpl_id`, `product_id` (optionnel pour cibler une variante précise), `product_qty`, `product_uom_id`, `bom_line_ids` (`mrp.bom.line`), `company_id`.
- **Ordres de fabrication (`mrp.production` — `addons/mrp/models/mrp_production.py`)** :
  - Quantité prévue (`product_qty`) vs quantité réellement produite (`qty_producing`).
  - Mouvements de consommation des composants (`move_raw_ids`) et d'entrée du produit fini en stock (`move_finished_ids`).
  - Gestion des unités de mesure (conversion automatique via `uom` entre kg, tonne, sac) et ajustement des quantités réellement consommées avant clôture.
  - Traçabilité des lots : `lot_producing_ids` pour le produit fini + sélection des lots de matières premières sur `move_raw_ids`.
  - Pertes de fabrication : `scrap_ids` (`stock.scrap`, `production_id`) permettant de mettre au rebut des matières premières ou des produits finis défectueux.
  - Isolation **multi-entreprises** native via `company_id` sur `mrp.bom` et `mrp.production`.
- **Valorisation et coûts (`mrp_account` — `addons/mrp_account/models/mrp_production.py`)** :
  - Méthode `_cal_price()` calculant le coût total du lot fabriqué :
    $$\text{Coût total} = \sum \text{move.value (composants consommés)} + \text{coût postes de charge} + (\text{extra\_cost} \times \text{quantité})$$
  - Supporte les lignes analytiques sur les composants consommés et les postes de charge.

### 1.3. Différences avec Odoo 19 Enterprise

- **Enterprise uniquement** : `mrp_workorder` (interface atelier tablette), `mrp_subcontracting` (sous-traitance avancée), `quality_mrp` (points de contrôle qualité intégrés aux OF).
- **Conséquence** : Aucun de ces modules Enterprise n'est nécessaire pour la fabrication d'aliments composés à la ferme. **`mrp` + `mrp_account` en Community suffisent intégralement.**

---

## 2. Analyse fonctionnelle des scénarios métier

### Scénario A — Fabrication d'un aliment composé (1 000 kg d'aliment concentré ovin)
- **Nomenclature `mrp.bom` (type `normal`)** : Produit fini = *Aliment concentré ovin* (`1 000 kg`). Lignes : Maïs (`400 kg`), Orge (`250 kg`), Son de blé (`200 kg`), Tourteau de soja (`120 kg`), Complément minéral (`30 kg`).
- **Ordre de fabrication (`mrp.production`)** :
  - Lancement d'un OF de `1 000 kg` dans l'entrepôt de l'exploitation cible.
  - Consommation : les quantités théoriques sont pré-remplies et modifiables pour saisir les **quantités réellement consommées** (ex. 405 kg de maïs).
  - Production & pertes : si le mélange réel produit `985 kg` au lieu de `1 000 kg`, `qty_producing` est saisi à `985 kg` (ou `15 kg` déclarés en `stock.scrap`). Le coût total des matières réellement consommées est automatiquement réparti sur les `985 kg` entrés en stock, reflétant le coût de revient réel au kg.
  - Traçabilité : chaque matière première utilisée peut être tracée par `stock.lot` et le lot d'aliment fini (`lot_producing_ids`) hérite de l'historique de l'OF.

### Scénario B — Plusieurs recettes alimentaires
- **Deux approches natives compatibles** :
  1. **Articles distincts** (recommandé par défaut) : 1 article par recette (*Aliment concentré ovin*, *Aliment concentré caprin*, *Aliment engraissement bovin*, *Aliment lactation*), chacun avec sa `mrp.bom`. Avantage : coût de revient, stock et seuils de rupture parfaitement séparés et lisibles dans les rations.
  2. **Variantes d'articles** : 1 modèle *Aliment concentré* avec attribut *Formulation / Stade* et 1 `mrp.bom` par variante (`product_id`). Utile si les recettes sont très nombreuses, mais alourdit légèrement le suivi des stocks par variante.

### Scénario C — Exploitation qui achète directement ses aliments finis
- Si le client n'installe pas `mrp` / `amanus_livestock_feeding_mrp` (ou n'utilise pas de nomenclature sur cet article), l'aliment est acheté directement via `purchase` (`purchase_stock`), réceptionné en stock, affecté à une `amanus.ration` et distribué aux animaux via `amanus_livestock_feeding`.
- **Aucune dépendance obligatoire à `mrp`**. Un même client peut même acheter certains aliments finis et en fabriquer d'autres.

### Scénario D — Flux complet : Achat MP → Fabrication → Ration → Distribution → Coût
1. Achat des matières premières (Maïs, Orge, Soja...) via `purchase` → réception en stock (`stock`).
2. Ordre de fabrication (`mrp.production`) → déduction des matières premières + entrée en stock de l'*Aliment concentré ovin* valorisé au coût réel.
3. Création/affectation d'une ration (`amanus.ration`) utilisant l'article *Aliment concentré ovin* (ex. `1,5 kg/ovin/jour`).
4. Distribution validée (`amanus.feed.distribution`) → sortie du stock d'*Aliment concentré ovin* (`stock.picking`).
5. Imputation du coût alimentaire (`amanus_livestock_finance_feeding`) sur le lot/animal à partir du coût unitaire de l'aliment fini sorti du stock.

---

## 3. Séparation obligatoire : `mrp.bom` vs `amanus.ration`

| Critère | Nomenclature de fabrication (`mrp.bom`) | Ration Amanus (`amanus.ration`) |
|---|---|---|
| **Objet métier** | Recette industrielle / mélange d'un **article aliment** | Régime nutritionnel quotidien d'un **animal ou lot** |
| **Unité de référence** | Quantité produite (ex. `1 000 kg` fabriqués) | Quantité par animal et par jour (ex. `1,5 kg/tête/jour`) |
| **Intrants** | Matières premières brutes (maïs, orge, son...) | Aliments finis (achetés ou fabriqués) + fourrages |
| **Impact stock** | Déduit les MP, **crée** du stock d'aliment fini | **Consomme** du stock d'aliment fini lors des distributions |
| **Acteurs** | Magasinier / Responsable fabrication | Responsable alimentation / Zootechnicien |

Les deux objets restent **totalement indépendants** : ils ne partagent que le référentiel article (`product.product` = l'aliment fini produit par l'un et consommé par l'autre).

---

## 4. Architecture recommandée et dépendances techniques

### Principe : Module pont optionnel `amanus_livestock_feeding_mrp`

Pour préserver l'indépendance de `amanus_livestock_core` et `amanus_livestock_feeding` :
- **`amanus_livestock_feeding`** ne dépend **pas** de `mrp`.
- Un nouveau module optionnel **`amanus_livestock_feeding_mrp`** est créé (non `auto_install`, activé uniquement pour les clients qui fabriquent leurs aliments).

| Module | `depends` | Rôle |
|---|---|---|
| `amanus_livestock_feeding` | `['amanus_livestock_herd', 'stock', 'product_expiry']` | Rations, besoins théoriques, distributions, sorties stock (inchangé). |
| **`amanus_livestock_feeding_mrp`** | `['amanus_livestock_feeding', 'mrp', 'mrp_account']` | Ajoute `farm_id` sur `mrp.bom` et `mrp.production`, règles `ir.rule` multi-exploitations sur les OF, bouton/alerte « Fabriquer » depuis les besoins prévisionnels d'alimentation, et traçabilité coût/lot vers l'alimentation. |

- **Aucun cycle de dépendance** : `amanus_livestock_feeding_mrp` est une feuille qui dépend de `amanus_livestock_feeding` et de `mrp`/`mrp_account`.
- **Aucune modification du socle** : `amanus_livestock_core` et `amanus_livestock_herd` restent intacts.

---

## 5. Flux de stock et financiers (Zéro double comptabilisation)

1. **Achat des matières premières** :
   - Facture fournisseur (`account.move`) → comptabilité générale.
   - Réception (`stock.picking`) → entrée en stock MP valorisée (prix d'achat + `stock_landed_costs`). **Non imputé au coût animal/lot.**
2. **Fabrication (`mrp.production`)** :
   - À la clôture de l'OF : les MP (`move_raw_ids`) sont déduites du stock ; le produit fini (`move_finished_ids`) entre en stock avec un coût unitaire calculé par `mrp_account._cal_price()` = $\frac{\text{Valeur MP consommées} + \text{Frais indirects fabrication (extra\_cost)}}{\text{Quantité réellement produite}}$.
   - **Pertes de fabrication** : si `985 kg` sont produits avec `1 000 kg` de MP, la perte de rendement augmente naturellement le coût unitaire du produit fini (ou est passée en rebut `stock.scrap` en charge d'exploitation).
   - **Frais indirects de fabrication** (énergie broyeur, main-d'œuvre atelier) : intégrables via `extra_cost` ou postes de charge `mrp.workcenter` dans `mrp_account`.
   - **Toujours non imputé au coût animal/lot à ce stade** (l'aliment fabriqué est en stock).
3. **Distribution aux animaux (`amanus.feed.distribution`)** :
   - À la validation de la distribution : sortie du stock de l'aliment fini valorisé au coût de revient issu de la fabrication.
   - C'est **uniquement cette sortie de distribution** qui alimente le coût alimentaire du lot/animal dans `amanus_livestock_finance_feeding`.
   - **Résultat** : Les matières premières ne sont comptées qu'une seule fois (incorporées dans le coût de l'aliment fini, puis transférées à l'animal au moment de sa consommation).

---

## 6. Priorisation recommandée

| Option | Pertinence | Recommandation |
|---|---|---|
| **V1.0 (P0)** | Faible | **Déconseillé.** Alourdit la V1.0 avec `mrp` + `mrp_account` alors que la priorité V1.0 est le cheptel, les achats/ventes et les rations de base. |
| **V1.1 (P1 — module optionnel)** | Moyenne | Envisageable uniquement si un client pilote fabrique déjà ses aliments dès le démarrage. |
| **V2 (P2 — évolution optionnelle)** | **Forte (Recommandé)** | **Recommandé en P2** (ou en V1.1 optionnelle activable à la demande), car le cahier des charges V1 ne mentionne pas la fabrication industrielle d'aliments et la séparation native `mrp` permet de l'ajouter sans refonte ultérieure. |

---

## 7. Risques et limites identifiés

1. **Complexité terrain** : la saisie d'ordres de fabrication (`mrp.production`) exige une rigueur magasinier (pesée des MP consommées et du mélange fini) parfois lourde pour des petites exploitations.
2. **Valorisation comptable (`stock_account` / `mrp_account`)** : nécessite une configuration propre des catégories d'articles (CUMP / FIFO) pour que le coût unitaire de l'aliment fabriqué reflète fidèlement le prix réel des MP.
3. **Multi-exploitations** : sans l'extension `farm_id` + `ir.rule` dans `amanus_livestock_feeding_mrp`, un responsable de la Ferme A pourrait voir les nomenclatures ou OF de la Ferme B.

---

## 8. Conclusion et recommandation finale

- **Intégration recommandée ?** **Oui**, via le module standard Odoo 19 Community `mrp` + `mrp_account`, encapsulé dans un module pont optionnel.
- **Modules concernés** : création d'un nouveau module optionnel **`amanus_livestock_feeding_mrp`** (aucune modification du socle `core` ni de `herd` ; `amanus_livestock_feeding` reste autonome).
- **Modifications nécessaires dans l'architecture existante** : aucune refonte ; simple ajout du module optionnel `amanus_livestock_feeding_mrp` dans `addons/bridges/` (ou `addons/`).
- **Estimation complémentaire indicative** : **8 à 12 JH** (configuration `mrp`/`mrp_account` & valorisation : 3 JH ; développement `amanus_livestock_feeding_mrp` avec `farm_id`, `ir.rule`, lien besoins prévisionnels → OF et traductions FR/AR : 5–7 JH ; tests E2E & non-double comptabilisation : 2 JH). *(Estimation indicative non contractuelle.)*
- **Décisions attendues d'Amanus** :
  1. Confirmer le classement de la fabrication d'aliments en **P2** (ou en option **P1** pour un client pilote).
  2. Confirmer si la gestion des formulations utilise **1 article par recette** (recommandé) ou des variantes d'articles.
  3. Valider la prise en compte des frais indirects d'atelier (broyage/mélange) via `extra_cost` ou uniquement le coût des matières premières.
