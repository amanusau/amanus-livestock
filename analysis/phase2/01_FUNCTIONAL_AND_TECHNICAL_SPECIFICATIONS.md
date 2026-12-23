# D2.1 — SPÉCIFICATIONS FONCTIONNELLES ET TECHNIQUES DÉTAILLÉES

**Périmètre** : 11 modules principaux + 7 micro-modules ponts (+ note d'extension P2 MRP).  
**Référence technique** : Odoo 19.0 Community (`LGPL-3`), compatibilité structurelle Enterprise.  
**Statut des décisions** : Intègre `Q-01` à `Q-11` confirmées ; utilise `DEC-02` et `DEC-04` à `DEC-09` comme **hypothèses provisoires de conception** (validation Amanus requise avant Phase 3).

---

## Résolution technique des dépendances P0 / P1 (Préalable)

Pour respecter strictement l'indépendance du socle **P0 (V1.0)** sans tirer de modules P1 (`product_expiry`, `stock_landed_costs`) :
- `amanus_livestock_feeding` et `amanus_livestock_health` dépendent en P0 uniquement de `['amanus_livestock_herd', 'stock']` (sans `product_expiry`).
- `amanus_livestock_purchase` dépend en P0 uniquement de `['amanus_livestock_herd', 'purchase_stock']` (sans `stock_landed_costs`).
- Deux **micro-modules ponts P1 (`auto_install: True`)** assurent l'extension dès que les modules Odoo P1 sont installés :
  - `amanus_livestock_stock_expiry` (`depends: ['amanus_livestock_core', 'product_expiry']`) → active les alertes d'expiration sur médicaments et aliments.
  - `amanus_livestock_purchase_landed` (`depends: ['amanus_livestock_purchase', 'stock_landed_costs']`) → ajoute l'imputation des frais annexes sur stocks et animaux achetés.

---

## MODULE 1 — `amanus_livestock_core` (Socle commun)

1. **Objectifs & Périmètre** : Infrastructure multi-exploitations, référentiels espèces/races, bâtiments/enclos, sécurité multi-fermes, audit immuable, alertes et socle i18n FR (P0) / AR RTL (P1).
2. **P0 / P1 / P2** : **P0** : fermes, enclos de base, espèces/races, 13 profils, `ir.rule` fermes, `amanus.audit.log`, paramètres généraux, FR. **P1** : capacités/alertes dépassement, `amanus.alert` centralisé, circuits d'approbation avancés, AR + RTL. **P2** : nouvelles espèces (volailles, apiculture, lapins, équidés).
3. **Modèles** : `amanus.farm`, `amanus.enclosure`, `amanus.species`, `amanus.breed`, `amanus.audit.log`, `amanus.alert` (P1), extensions `res.company`, `res.users`, `res.config.settings`.
4. **Champs clés** :
   - `amanus.farm` : `code` (Char), `name` (Char), `company_id` (M2o `res.company`), `warehouse_id` (M2o `stock.warehouse`), `manager_id` (M2o `res.users`), `species_ids` (M2m), `active` (Boolean).
   - `amanus.enclosure` : `code`, `name`, `farm_id` (M2o), `enclosure_type` (Selection: `building`, `barn`, `sheepfold`, `goat_shed`, `pen`), `max_capacity` (Integer, P1), `current_occupancy` (Integer compute), `allowed_species_ids` (M2m), `stock_location_id` (M2o optionnel).
   - `amanus.species` : `code`, `name`, `gestation_days_min/avg/max` (Integer), `tracking_mode` (Selection: `individual`, `collective`, `hybrid`).
   - `amanus.audit.log` : `user_id`, `create_date`, `company_id`, `farm_id`, `model_name`, `res_id`, `operation_type` (Selection), `old_value` (Text), `new_value` (Text), `reason` (Text, obligatoire sur opérations sensibles).
5. **Relations** : `res.company` 1–N `amanus.farm` 1–N `amanus.enclosure` ; `amanus.species` 1–N `amanus.breed`.
6. **Vues** : Liste, Formulaire, Kanban (fermes/enclos avec taux d'occupation), Recherche (filtres société/ferme/espèce), Pivot (effectifs par enclos).
7. **Boutons & Actions** : *Activer/Désactiver exploitation*, *Consulter historique audit*, *Traiter/Clôturer alerte* (P1).
8. **Méthodes métier** : `_log_sensitive_action(model, res_id, op_type, old_val, new_val, reason)`, `_check_capacity_threshold()` (P1), `_get_user_allowed_farms()`.
9. **Contraintes** : Unicité `(code, company_id)` sur `farm`, `enclosure`, `species`. Interdiction de supprimer (`unlink`) un enregistrement `amanus.audit.log`.
10. **Règles de gestion** : Désactivation d'un module optionnel via `res.config.settings` (groupes techniques) sans suppression des données (`DEC-06`). Architecture QWeb/CSS neutre (`margin-inline-start`) dès P0 pour `Q-10`.
11. **Dépendances** : `['base', 'mail', 'stock']` *(sans `l10n_ma`, `DEC-05`)*.
12. **Scénario** : Création Société → Création Ferme Marrakech (liée à `stock.warehouse`) → Création Bergerie A → Restriction d'un responsable à Ferme Marrakech uniquement.

---

## MODULE 2 — `amanus_livestock_herd` (Gestion du cheptel)

1. **Objectifs & Périmètre** : Gestion des animaux individuels et lots mixtes multi-espèces, individualisation progressive, mouvements, pesées/GMQ, inventaires physiques, mortalité et généalogie.
2. **P0 / P1 / P2** : **P0** : fiches individuelles, lots mixtes (`lot.line`), identification interne/officielle, mouvements, individualisation progressive, statuts, pesées, historique, inventaire, mortalité. **P1** : GMQ & courbes pondérales, généalogie visuelle, QR/code-barres. **P2** : rapports avancés performance.
3. **Modèles** : `amanus.animal`, `amanus.herd.lot`, `amanus.herd.lot.line`, `amanus.animal.move`, `amanus.weighing`, `amanus.herd.inventory`, `amanus.herd.inventory.line`, plus assistant `amanus.individualize.wizard`.
4. **Champs clés** :
   - `amanus.animal` : `internal_ref` (Char, séquence), `official_ear_tag` (Char), `secondary_tag`, `barcode`, `species_id`, `breed_id`, `sex` (`male`/`female`), `birth_date` (Date, non obligatoire si inconnue), `birth_date_estimated` (Boolean), `origin` (`born`/`purchased`/`transferred`), `entry_date`, `initial_weight`, `current_weight` (Float compute), `farm_id`, `enclosure_id`, `origin_lot_id`, `origin_lot_line_id`, `father_id`, `mother_id`, `state` (`planned`/`in_stock`/`quarantine`/`sold`/`transferred`/`deceased`/`culled`/`missing`), `accumulated_cost` (Monetary, lié Finance P1).
   - `amanus.herd.lot` : `reference`, `name`, `farm_id`, `enclosure_id`, `activity_type` (`fattening`/`breeding`/`rearing`/`production`), `state` (`draft`/`active`/`closed`), `line_ids` (O2m → `amanus.herd.lot.line`), `total_headcount` (Integer compute).
   - `amanus.herd.lot.line` : `lot_id`, `species_id`, `breed_id`, `initial_qty`, `current_qty`, `avg_weight`, `accumulated_cost` (Monetary).
   - `amanus.animal.move` : `move_type` (`purchase`/`birth`/`farm_transfer`/`enclosure_transfer`/`lot_change`/`individualization`/`temp_out`/`temp_return`/`sale`/`mortality`/`cull`/`missing`), `date`, `animal_id` ou `lot_line_id`, `qty`, `src_farm_id`, `src_enclosure_id`, `dest_farm_id`, `dest_enclosure_id`, `reason`, `state` (`draft`/`done`/`cancelled`).
   - `amanus.weighing` : `date`, `animal_id` ou `lot_line_id`, `weight_kg`, `weighing_type`, `gmq` (Float compute P1).
5. **Relations** : `amanus.herd.lot` 1–N `amanus.herd.lot.line` ; `amanus.herd.lot.line` 1–N `amanus.animal` (`origin_lot_line_id`) ; `amanus.animal` auto-référencé (`father_id`, `mother_id`).
6. **Vues** : Liste, Formulaire (onglet historique chronologique consolidé), Kanban (par statut/enclos), Recherche (espèce, race, statut, ferme), Pivot (effectifs).
7. **Boutons & Actions** : *Individualiser* (ouvre wizard), *Transférer*, *Enregistrer pesée*, *Déclarer mortalité*, *Valider inventaire*, *Arbre généalogique* (P1).
8. **Méthodes métier** : `action_individualize(qty, animals_vals)`, `action_validate_move()`, `_compute_gmq()` (retourne `False` si `< 2` pesées ou `delta_days <= 0`), `action_validate_inventory()`.
9. **Contraintes** :
   - SQL : `current_qty >= 0` sur `amanus.herd.lot.line` ; unicité `(official_ear_tag, species_id, company_id)` si renseigné.
   - Python `@api.constrains` : `father_id != id` et `mother_id != id` (anti-boucle généalogique) ; cohérence `animal.species_id == lot_line.species_id` ; interdiction de double comptage (un animal individualisé a `origin_lot_line_id` pour traçabilité, mais n'est plus inclus dans `lot_line.current_qty`).
10. **Règles de gestion** : Les mouvements validés sont immuables (`state='done'`). Les sorties temporaires (`temp_out`) conservent l'animal dans le patrimoine avec trace jusqu'à `temp_return`.
11. **Dépendances** : `['amanus_livestock_core', 'mail']`.
12. **Scénario complexe — Lots mixtes & Individualisation progressive** : Lot `LOT-01` contient `line 1` (60 ovins, coût 60 000 MAD) et `line 2` (20 caprins, coût 18 000 MAD). Individualisation de 20 ovins sur `line 1` → création de 20 `amanus.animal`, `line 1.current_qty` passe à 40, coût transféré = 20 × 1 000 = 20 000 MAD, `line 1` conserve 40 000 MAD. Zéro double comptage.

---

## MODULE 3 — `amanus_livestock_purchase` (Achats et approvisionnements)

1. **Objectifs & Périmètre** : Achats d'animaux, aliments, médicaments et équipements ; pont vers le cheptel à réception ; demandes d'achat internes (P1) ; frais annexes (P1).
2. **P0 / P1 / P2** : **P0** : fournisseurs, commandes, réceptions partielles, entrée cheptel après validation réception, factures fournisseurs. **P1** : paiements/échéances, `amanus.purchase.request` + approbation multi-critères, frais annexes (`amanus_livestock_purchase_landed`), écarts. **P2** : reporting avancé fournisseurs.
3. **Modèles** : Extensions `purchase.order`, `purchase.order.line`, `stock.picking` ; nouveau en P1 : `amanus.purchase.request`, `amanus.purchase.request.line`, assistant `amanus.purchase.herd.entry.wizard`.
4. **Champs clés** : `farm_id` sur `purchase.order` et `stock.picking` ; `is_livestock_purchase` (Boolean), `target_lot_id`, `species_id`, `acquisition_mode` (`individual`/`collective`) sur `purchase.order.line` / `stock.picking`.
5. **Relations** : `purchase.order` → `stock.picking` → `amanus.herd.lot` / `amanus.animal` (via `amanus.animal.move` de type `purchase`).
6. **Vues** : Héritage formulaire/liste `purchase.order` et `stock.picking` (bouton intelligent *Entrée Cheptel*) ; vues Liste/Formulaire/Kanban pour `amanus.purchase.request` (P1).
7. **Boutons & Actions** : *Soumettre / Approuver demande* (P1), *Créer commande*, *Enregistrer au cheptel* (à la validation de réception).
8. **Méthodes métier** : `_create_herd_entries_from_picking()` (déclenché uniquement quand `picking.state == 'done'`).
9. **Contraintes** : Interdiction de transformer une `amanus.purchase.request` en `purchase.order` tant que les approbations requises ne sont pas validées.
10. **Règles de gestion** : L'entrée au cheptel ne se fait **jamais** à la commande, uniquement après réception physique validée (`stock.picking` `done`).
11. **Dépendances** : `['amanus_livestock_herd', 'purchase_stock']` en P0 *(frais annexes P1 via pont `amanus_livestock_purchase_landed`)*.
12. **Scénario** : Commande de 100 ovins → Réception partielle de 60 → Création lot de 60 ovins + coût d'acquisition associé → Réception solde 40 → Ajout au lot (100).

---

## MODULE 4 — `amanus_livestock_sale` (Ventes et commercialisation)

1. **Objectifs & Périmètre** : Devis, commandes, vente individuelle, vente de lot, vente partielle, vente au poids réel (`VE007` confirmée P0), sorties cheptel à livraison et facturation.
2. **P0 / P1 / P2** : **P0** : clients, devis, commandes, vente individuelle/lot/partielle/au poids réel, livraison → sortie cheptel, facturation. **P1** : paiements/acomptes, vente produits issus de production, contrôles sanitaires (via pont `sale_health`), tarifs spécifiques clients. **P2** : marges avancées.
3. **Modèles** : Extensions `res.partner` (typologie client élevage), `sale.order`, `sale.order.line`, `stock.picking`, `stock.move`.
4. **Champs clés** : `farm_id` sur `sale.order` et `stock.picking` ; sur `sale.order.line` : `sale_mode` (`individual`/`lot_full`/`lot_partial`/`product`), `animal_ids` (M2m `amanus.animal`), `herd_lot_line_id` (M2o `amanus.herd.lot.line`), `sold_qty` (Integer), `pricing_mode` (`fixed`/`per_head`/`per_kg`/`per_lot`), `estimated_weight_kg`, `actual_weight_kg` (saisi à la pesée d'expédition sur `stock.picking`).
5. **Relations** : `sale.order.line` ↔ `amanus.animal` / `amanus.herd.lot.line` ; `stock.picking` → `amanus.animal.move` (`sale`).
6. **Vues** : Héritage `sale.order` et `stock.picking` (saisie `actual_weight_kg` à la livraison).
7. **Boutons & Actions** : *Sélectionner animaux/lot*, *Peser et valider livraison*, *Facturer sur livré*.
8. **Méthodes métier** : `_validate_herd_availability()` (vérifie que l'animal est `in_stock` et `lot_line.current_qty >= sold_qty`), `_recompute_weight_price()` (recalcule le prix ligne commande/facture à partir de `actual_weight_kg` validé sur le bon de livraison), `_process_herd_exit_on_delivery()`.
9. **Contraintes** : Blocage strict si un animal est déjà `sold`/`deceased` ou si `sold_qty > lot_line.current_qty`.
10. **Règles de gestion** : La sortie définitive (`state = 'sold'`) n'intervient qu'à la validation du `stock.picking`, jamais au simple devis.
11. **Dépendances** : `['amanus_livestock_herd', 'sale_stock']`.
12. **Scénario complexe — Vente partielle + Vente au poids réel** : Lot de 70 ovins → Commande de 20 têtes estimées à 40 kg/tête à 65 MAD/kg → À l'embarquement sur le BL, pesée réelle = `830 kg` → Validation BL : `lot_line.current_qty` passe à 50, mouvement sortie de 20 têtes créé, ligne de commande ajustée à `830 × 65 = 53 950 MAD` pour facturation.

---

## MODULE 5 — `amanus_livestock_feeding` (Alimentation et nutrition)

1. **Objectifs & Périmètre** : Catalogue d'aliments, bibliothèque de rations, affectations, calcul besoins théoriques, distributions réelles, sorties de stock multi-lots et coûts alimentaires.
2. **P0 / P1 / P2** : **P0** : catalogue aliments (`product.template`), stocks alimentaires, UoM, création rations, affectation lots, calcul besoins théoriques, distributions & sorties stock. **P1** : coûts alimentaires historisés, rations individuelles, pertes, alertes rupture prévisionnelles, dates d'expiration (via pont `stock_expiry`), analyse consommations. **P2** : comparatifs & nutrition avancée.
3. **Modèles** : Extension `product.template` (`is_livestock_feed`, `feed_category`, `target_species_ids`) ; nouveaux : `amanus.ration`, `amanus.ration.line`, `amanus.ration.assignment`, `amanus.feed.distribution`, `amanus.feed.distribution.line`, `amanus.feed.loss`.
4. **Champs clés** :
   - `amanus.ration` : `code`, `name`, `species_id`, `animal_category`, `phase`, `line_ids` (aliment, qty/tête/jour, UoM), `estimated_daily_cost`.
   - `amanus.feed.distribution` : `date`, `farm_id`, `assignment_id`, `target_animal_id` ou `target_lot_line_id`, `state` (`draft`/`validated`/`cancelled`), `line_ids`.
   - `amanus.feed.distribution.line` (`DEC-09`) : `product_id`, `theoretical_qty`, `distributed_qty`, `consumed_qty`, `stock_move_id` (M2o `stock.move`), `return_move_ids` (O2m retours), `lot_ids` (M2m `stock.lot` compute), `net_qty_by_lot` (calculé : $\sum Q_{\text{sortie}} - \sum Q_{\text{retour}}$).
5. **Relations** : `amanus.ration` 1–N `amanus.ration.line` ; `amanus.feed.distribution.line` 1–1 `stock.move` 1–N `stock.move.line` (`stock.lot`).
6. **Vues** : Liste, Formulaire, Kanban, Recherche, Pivot (consommations théoriques vs distribuées par ferme/espèce).
7. **Boutons & Actions** : *Affecter ration*, *Générer distribution du jour*, *Valider distribution* (crée `stock.move`), *Enregistrer retour stock*, *Déclarer perte*.
8. **Méthodes métier** : `_compute_theoretical_needs(date_from, date_to)` (intègre les variations quotidiennes d'effectif), `action_validate_distribution()` (génère et valide le mouvement de sortie stock FIFO/FEFO multi-lots), `action_return_feed()`.
9. **Contraintes** : Blocage de validation si stock disponible insuffisant dans l'entrepôt de `farm_id`. Historisation obligatoire des changements de ration (`date_start`, `date_end`).
10. **Règles de gestion** : Distinction explicite `theoretical_qty` vs `distributed_qty` vs `consumed_qty` (CDC § 4.7).
11. **Dépendances** : `['amanus_livestock_herd', 'stock']` *(pas de `mrp` ni de `product_expiry` en P0)*.
12. **Scénario complexe — Distribution multi-lots & retour** : Distribution de 500 kg d'aliment prélève 300 kg sur `Lot A` et 200 kg sur `Lot B` via `stock.move.line`. Retour de 50 kg sur `Lot B` → consommation nette tracée = 300 kg `Lot A` + 150 kg `Lot B`.

---

## MODULE 6 — `amanus_livestock_health` (Santé et suivi vétérinaire)

1. **Objectifs & Périmètre** : Dossiers sanitaires, interventions vétérinaires, vaccinations, traitements, quarantaines, délais d'attente, mortalités sanitaires et stock médicaments.
2. **P0 / P1 / P2** : **P0** : fiches sanitaires individuelles et par lot (`lot_line_id`), interventions, traitements, vaccinations, historique, mortalités. **P1** : stock médicaments & péremptions (via pont `stock_expiry`), **quarantaines**, **délais d'attente**, rappels/alertes, coûts sanitaires. **P2** : statistiques avancées.
3. **Modèles** : `amanus.health.intervention`, `amanus.vaccination.program`, `amanus.vaccination`, `amanus.treatment`, `amanus.quarantine` (P1), `amanus.withdrawal.period` (P1), `amanus.health.derogation` (P1, `Q-07`).
4. **Champs clés** :
   - `amanus.treatment` : `reference`, `farm_id`, `animal_ids` / `lot_line_ids`, `medicament_id` (`product.product`), `dosage`, `route`, `date_start`, `date_end`, `state` (`planned`/`in_progress`/`done`/`interrupted`), `stock_move_id`, `withdrawal_meat_days` (P1), `withdrawal_milk_days` (P1).
   - `amanus.quarantine` : `farm_id`, `animal_ids` / `lot_line_ids`, `quarantine_enclosure_id`, `reason`, `date_start`, `expected_end_date`, `actual_end_date`, `exit_validated_by`, `state` (`active`/`released`).
   - `amanus.withdrawal.period` : `target_type` (`meat`/`milk`/`other`), `date_start`, `duration_days`, `date_end` (compute), `active_restriction` (Boolean compute).
5. **Relations** : `amanus.treatment` → `stock.move` (sortie médicaments) ; `amanus.treatment` 1–N `amanus.withdrawal.period`.
6. **Vues** : Liste, Formulaire, Kanban (traitements/quarantaines actifs), Calendrier (rappels vaccins), Pivot (incidents/coûts).
7. **Boutons & Actions** : *Démarrer traitement*, *Consommer médicament*, *Placer en quarantaine*, *Autoriser sortie quarantaine*, *Déclarer mortalité* (distingue mort-né vs né vivant décédé).
8. **Méthodes métier** : `check_sanitary_restrictions(animal_ids, lot_line_ids, product_type)` (retourne restrictions actives : quarantaine ou délai d'attente).
9. **Contraintes** : Sortie de quarantaine réservée aux profils autorisés (`Vétérinaire` / `Direction`) avec trace dans `amanus.audit.log`.
10. **Règles de gestion** : Les délais d'attente proviennent des paramètres saisis par le vétérinaire, jamais calculés arbitrairement par le logiciel.
11. **Dépendances** : `['amanus_livestock_herd', 'stock']`.
12. **Scénario** : Traitement antibiotique sur vache laitière → délai d'attente lait 5 jours créé → blocage automatique de mise en stock conforme du lait et de vente de l'animal pendant 5 jours (sauf dérogation `Q-07`).

---

## MODULE 7 — `amanus_livestock_reproduction` (Reproduction et généalogie — P1/P2)

1. **Objectifs & Périmètre** : Reproducteurs, saillies naturelles, inséminations artificielles, gestations, mises bas, nouveau-nés, sevrage, généalogie et campagnes.
2. **P0 / P1 / P2** : **P0** : champs `father_id`/`mother_id` déjà présents dans `amanus.animal`. **P1** : reproducteurs, saillies, IA, gestations, mises bas, nouveau-nés, mort-nés, sevrage, généalogie, indicateurs de base. **P2** : campagnes comparatives, analyses avancées reproducteurs.
3. **Modèles** : `amanus.breeding`, `amanus.gestation`, `amanus.birth`, `amanus.weaning`, `amanus.breeding.campaign` (P2).
4. **Champs clés** : `female_id`, `male_id` (ou `semen_ref` / `donor_origin`), `breeding_type` (`natural`/`ai`), `date`, `gestation_state` (`suspected`/`confirmed`/`unconfirmed`/`aborted`/`delivered`), `expected_birth_date` (calculée via `species_id.gestation_days_avg`, modifiable), `born_total`, `born_alive`, `stillborn` (mort-nés), `weaning_date`, `weaning_weight`.
5. **Relations** : `amanus.breeding` 1–1 `amanus.gestation` 1–1 `amanus.birth` → crée `N` `amanus.animal` (ou incrémente `lot_line`).
6. **Vues** : Liste, Formulaire, Kanban (gestations à confirmer / mises bas proches), Pivot (taux prolificité/gestation), Arbre généalogique.
7. **Boutons & Actions** : *Confirmer gestation*, *Enregistrer mise bas*, *Créer nouveau-nés*, *Enregistrer sevrage*.
8. **Méthodes métier** : `_compute_expected_birth_date()`, `action_validate_birth()` (crée les fiches nouveau-nés, lie `father_id`/`mother_id`, met à jour les effectifs).
9. **Contraintes** : Vérification sexe (`female_id.sex == 'female'`, `male_id.sex == 'male'`) et même espèce ; alerte si lien de parenté proche.
10. **Règles de gestion** : Les mort-nés sont comptabilisés dans les statistiques de mise bas et mortalité néonatale sans créer d'animal actif `in_stock`.
11. **Dépendances** : `['amanus_livestock_herd', 'mail']`.
12. **Scénario** : Saillie caprine → confirmation gestation à J+30 → alerte J-7 avant mise bas → mise bas (2 nés vivants, 0 mort-né) → création 2 chevreaux liés aux parents → sevrage à J+75 vers lot croissance.

---

## MODULE 8 — `amanus_livestock_production` (Production animale — P1/P2)

1. **Objectifs & Périmètre** : Productions laitières (traites), viande, œufs, miel, laine et types configurables ; contrôle qualité compatible Community ; intégration stock et traçabilité.
2. **P0 / P1 / P2** : **P1** : types configurables, saisie productions & traites, contrôle qualité, entrée stock par lots traçables, pertes. **P2** : coûts de production détaillés, analyses avancées.
3. **Modèles** : `amanus.production.type`, `amanus.production`, `amanus.quality.check`, `amanus.production.loss`.
4. **Champs clés** : `production_type_id`, `date`, `milking_session` (`morning`/`evening`/`other`), `farm_id`, `animal_id` ou `lot_line_id`, `product_id`, `qty`, `uom_id`, `quality_state` (`pending`/`compliant`/`non_compliant`/`downgraded`/`rejected`), `stock_move_id`, `produced_lot_id` (`stock.lot`).
5. **Relations** : `amanus.production` 1–N `amanus.quality.check` ; `amanus.production` → `stock.move` (`stock.lot`).
6. **Vues** : Liste, Formulaire, Kanban (contrôles qualité), Graph/Pivot (courbes de traite journalière/mensuelle).
7. **Boutons & Actions** : *Soumettre contrôle qualité*, *Valider et mettre en stock*, *Déclarer rejet/perte*.
8. **Méthodes métier** : `action_validate_production()` (crée `stock.lot` traçable et mouvement d'entrée stock pour lots `compliant`/`downgraded`).
9. **Contraintes** : Un lot `rejected` ne peut pas entrer en stock commercialisable.
10. **Règles de gestion** : Activé uniquement pour les types de production configurés sur l'exploitation.
11. **Dépendances** : `['amanus_livestock_herd', 'stock']`.
12. **Scénario** : Traite matin 450 L → contrôle qualité *Conforme* → entrée en stock `Lot Lait-2026-12` → vente traçable vers laiterie.

---

## MODULE 9 — `amanus_livestock_finance` (Finance analytique & Rentabilité — P1/P2)

*(Note : Finance P0 — factures, paiements, journaux, `l10n_ma` — est couverte nativement par `account` + `l10n_ma` sans nécessiter ce module.)*

1. **Objectifs & Périmètre** : Analytique multi-plans, moteur de coût de revient (animal, lot, production), répartition hybride (`Q-06`), répartition des charges indirectes (`Q-08`), budgets (`P2`) et rentabilité.
2. **P0 / P1 / P2** : **P1** : plans analytiques, coût d'acquisition, coûts alimentaires/sanitaires, répartition hybride à l'individualisation/vente partielle, répartition charges indirectes, rentabilité ferme/lot/espèce. **P2** : `amanus.budget` (initial, révisé, engagé, réalisé, écarts), comparaisons campagnes.
3. **Modèles** : `amanus.cost.entry` (grand livre analytique élevage), `amanus.indirect.cost.allocation` + `line_ids`, `amanus.cost.allocation.rule`, `amanus.budget` (P2).
4. **Champs clés** :
   - `amanus.cost.entry` : `date`, `company_id`, `farm_id`, `species_id`, `animal_id`, `lot_line_id`, `cost_nature` (`acquisition`/`feed`/`health_individual`/`health_collective`/`labor`/`indirect`/`mortality_loss`/`cogs_exit`), `amount`, `source_model`, `source_id`, `analytic_line_id` (M2o `account.analytic.line`).
   - `amanus.indirect.cost.allocation` : `period_start`, `period_end`, `frequency` (`monthly`/`campaign`/`manual`), `charge_category` (`water`/`electricity`/`shared_labor`/`maintenance`/`general`), `allocation_key` (`headcount`/`live_weight`/`feed_consumption`/`work_hours`/`surface`/`manual_pct`), `total_amount`, `state`.
5. **Relations** : `amanus.cost.entry` → `amanus.animal` / `amanus.herd.lot.line` ; lien optionnel vers `account.analytic.line`.
6. **Vues** : Liste, Formulaire, Pivot (rentabilité / coût de revient décomposé par nature), Graph.
7. **Boutons & Actions** : *Calculer répartition indirecte*, *Valider imputation*, *Comparer budget/réalisé* (P2).
8. **Méthodes métier** :
   - `transfer_costs_on_individualization(lot_line, animals, method='hybrid')` (**`Q-06`**) :
     - Coût d'acquisition unitaire moyen du lot $\times N$ → transféré vers `animal_i`.
     - Coût alimentaire et soins collectifs accumulés du lot $\times \frac{N}{M}$ (ou prorata poids si poids individuels saisis à l'entrée) → transféré vers `animal_i`.
     - Soins individuels déjà enregistrés sur un animal restent 100 % attachés à cet animal.
     - Invariant vérifié : $\Delta C_{\text{lot\_line}} + \sum \Delta C_{\text{animal}_i} = 0$.
   - `allocate_indirect_costs()` (**`Q-08`**) : calcule le coefficient $w_k / \sum w_j$ selon la clé configurée pour la nature de charge (eau/élec → tête ou poids vif ; entretien bâtiment → surface ou effectif ; personnel partagé → temps de travail ou tête ; frais généraux → tête ou conso).
9. **Contraintes** : Interdiction de générer une `amanus.cost.entry` à la fois sur la facture d'achat d'un article stocké ET sur sa sortie de stock (règle anti-double comptabilisation).
10. **Règles de gestion** : `Q-09` respectée — le coût des sorties d'aliments/médicaments lit la valorisation réelle calculée par Odoo (`stock_move` / `stock_valuation_layer` ou coût unitaire paramétré chez le client).
11. **Dépendances** : `['amanus_livestock_herd', 'account', 'analytic']`.
12. **Scénario** : Répartition mensuelle de 10 000 MAD d'électricité et main-d'œuvre partagée sur 2 lots (60 % / 40 % au poids vif) → écritures traçables sans doublon.

---

## MODULE 10 — `amanus_livestock_operations` (Exploitations et opérations — P1/P2)

1. **Objectifs & Périmètre** : Personnel terrain par ferme, tâches opérationnelles/récurrentes, équipements et maintenance.
2. **P0 / P1 / P2** : **P1** : personnel (`hr.employee` étendu), tâches (`project.task` étendu), équipements (`maintenance.equipment` étendu). **P2** : maintenance préventive/corrective avancée, KPIs opérationnels.
3. **Modèles** : Extensions `hr.employee` (`farm_ids`, `primary_farm_id`, `livestock_role`, `assignment_history_ids`), `project.task` (`farm_id`, `enclosure_id`, `lot_id`, `validated_by_id`), `maintenance.equipment` (`farm_id`, `enclosure_id`), `maintenance.request` (`farm_id`, `parts_cost`, `service_cost`).
4. **Dépendances** : `['amanus_livestock_core', 'hr', 'project', 'maintenance']`.
5. **Scénario** : Création tâche récurrente hebdomadaire de pesée sur Bergerie A assignée au Berger → exécution → validation par Chef de ferme.

---

## MODULE 11 — `amanus_livestock_reporting` (Reporting et pilotage — P0/P1/P2)

1. **Objectifs & Périmètre** : Tableaux de bord consolidés et profilés, rapports PDF QWeb, exports Excel formatés.
2. **P0 / P1 / P2** : **P0** : tableau de bord général, effectifs, stocks, achats/ventes (FR). **P1** : tableaux de bord spécialisés (cheptel, alim, santé, repro, prod, finance, opé), centre de notifications, exports PDF & Excel, Arabe RTL. **P2** : comparatifs multi-exploitations normalisés.
3. **Modèles** : Vues SQL / modèles d'agrégation en lecture seule (`amanus.kpi.herd`, `amanus.kpi.profitability`), assistants d'export XLSX/PDF.
4. **Dépendances** : `['amanus_livestock_core', 'amanus_livestock_herd', 'spreadsheet_dashboard']`.

---

## LES 7 (+2) MICRO-MODULES PONTS (`auto_install: True`)

| Pont (`addons/bridges/`) | `depends` | Rôle fonctionnel exact |
|---|---|---|
| `amanus_livestock_sale_health` | `['amanus_livestock_sale', 'amanus_livestock_health']` | **P1 (`Q-07`)** : bloque automatiquement devis/commande/livraison si quarantaine ou délai d'attente actif ; gère la dérogation autorisée avec motif obligatoire et trace `amanus.audit.log`. |
| `amanus_livestock_production_health` | `['amanus_livestock_production', 'amanus_livestock_health']` | **P1** : vérifie les délais d'attente lait/viande avant validation de mise en stock conforme d'une production. |
| `amanus_livestock_production_sale` | `['amanus_livestock_production', 'amanus_livestock_sale']` | **P1** : trace les lots de production vendus (`stock.lot`) jusqu'à l'animal/lot d'origine. |
| `amanus_livestock_finance_feeding` | `['amanus_livestock_finance', 'amanus_livestock_feeding']` | **P1** : génère `amanus.cost.entry` (`feed`) à la validation des distributions alimentaires (net des retours). |
| `amanus_livestock_finance_health` | `['amanus_livestock_finance', 'amanus_livestock_health']` | **P1** : génère `amanus.cost.entry` (`health_individual` / `health_collective`) sur consommation médicaments & actes vétérinaires. |
| `amanus_livestock_finance_production` | `['amanus_livestock_finance', 'amanus_livestock_production']` | **P1/P2** : calcule le coût unitaire de production (L de lait, kg de viande, etc.). |
| `amanus_livestock_finance_operations` | `['amanus_livestock_finance', 'amanus_livestock_operations']` | **P1/P2** : impute les coûts de maintenance et main-d'œuvre directe/partagée. |
| `amanus_livestock_stock_expiry` *(nouveau pont P1)* | `['amanus_livestock_core', 'product_expiry']` | **P1** : isole `product_expiry` hors du socle P0 ; active alertes péremption médicaments/aliments/produits. |
| `amanus_livestock_purchase_landed` *(nouveau pont P1)* | `['amanus_livestock_purchase', 'stock_landed_costs']` | **P1** : isole `stock_landed_costs` hors du socle P0 ; répartit les frais annexes sur les achats d'animaux et de stocks. |

*(Extension optionnelle P2 hors V1 : `amanus_livestock_feeding_mrp` — `depends: ['amanus_livestock_feeding', 'mrp', 'mrp_account']`, non `auto_install`.)*
