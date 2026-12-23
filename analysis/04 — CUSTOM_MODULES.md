# 04 — MODULES SPÉCIFIQUES AMANUS LIVESTOCK

Ce document décrit les **11 modules spécifiques Amanus Livestock** identifiés à l'issue de l'analyse Fit & Gap. Chaque module est conçu pour fonctionner sur **Odoo 19 Community** tout en restant **100 % compatible avec Odoo 19 Enterprise**.

> **Décision architecturale clé** : La gestion des exploitations (`amanus.farm`), des bâtiments/enclos (`amanus.enclosure`), des espèces/races et de la sécurité multi-fermes est intégrée dans `amanus_livestock_core` (socle P0) plutôt que dans le module optionnel Opérations (`amanus_livestock_operations`), car tous les autres modules (Cheptel, Alimentation, Santé, Achats, Ventes) dépendent des exploitations et emplacements dès la V1.

---

## Vue d'ensemble des 11 modules

| N° | Nom technique | Domaine couvert | Catégorie | Priorité | Complexité |
|---|---|---|---|---|---|
| 1 | `amanus_livestock_core` | Socle commun, fermes, enclos, espèces/races, sécurité, audit, alertes | Socle obligatoire | **P0** | Élevée |
| 2 | `amanus_livestock_herd` | Cheptel (animaux, lots, individualisation, mouvements, pesées, inventaire) | Socle obligatoire | **P0** (P1 GMQ/QR) | Très élevée |
| 3 | `amanus_livestock_feeding` | Aliments, rations, besoins théoriques, distributions, stocks & coûts | Optionnel | **P0 / P1** | Élevée |
| 4 | `amanus_livestock_health` | Dossiers sanitaires, vaccins, traitements, quarantaine, attente, mortalité | Optionnel | **P0 / P1** | Élevée |
| 5 | `amanus_livestock_reproduction` | Reproducteurs, saillies, IA, gestations, naissances, sevrage, généalogie | Optionnel | **P1** (P2 campagnes) | Élevée |
| 6 | `amanus_livestock_production` | Productions (lait, viande, œufs, miel, laine), qualité, traçabilité stocks | Optionnel | **P1** (P2 coûts prod) | Élevée |
| 7 | `amanus_livestock_purchase` | Pont Achats ↔ Cheptel, demandes d'achat/approbation, frais annexes | Optionnel (V1) | **P0 / P1** | Moyenne |
| 8 | `amanus_livestock_sale` | Pont Ventes ↔ Cheptel/Santé, vente partielle lot, vente au poids | Optionnel (V1) | **P0 / P1** | Élevée |
| 9 | `amanus_livestock_finance` | Analytique élevage, coût de revient animal/lot, charges indirectes, budgets | Optionnel | **P0 / P1 / P2** | Très élevée |
| 10 | `amanus_livestock_operations` | Personnel par ferme, tâches opérationnelles, équipements & maintenance | Optionnel | **P1 / P2** | Moyenne |
| 11 | `amanus_livestock_reporting` | Tableaux de bord par profil, rapports QWeb PDF RTL, exports Excel avancés | Transversal | **P0 / P1 / P2** | Moyenne |

---

## Détail des modules à développer

### 1. `amanus_livestock_core` (Socle commun)
- **Objectif** : Fournir l'infrastructure métier, géographique, sécuritaire et de traçabilité partagée par toute la suite Amanus Livestock.
- **Fonctionnalités** :
  - Exploitations (`amanus.farm`) rattachées à `res.company` et à un entrepôt `stock.warehouse`.
  - Bâtiments, étables, bergeries, chèvreries et enclos (`amanus.enclosure`) avec capacité maximale, espèces autorisées et taux d'occupation.
  - Référentiels extensibles des espèces (`amanus.species`) et races (`amanus.breed`) avec paramètres biologiques par défaut.
  - Sécurité à deux niveaux : multi-entreprises (`res.company`) + multi-exploitations (`allowed_farm_ids` sur `res.users`, `ir.rule` transversales).
  - Configuration des 13 profils utilisateurs et droits granulaires.
  - Journal d'audit centralisé (`amanus.audit.log`) avec motif obligatoire sur opérations sensibles.
  - Centre d'alertes et notifications (`amanus.alert`) connecté à `mail.activity`.
  - Socle i18n Français / Arabe + support RTL.
- **Dépendances** : `base`, `mail`, `stock`, `l10n_ma`.
- **Priorité** : **P0** (alertes avancées et RTL complet P1).
- **Complexité** : Élevée.
- **Recommandation** : Figer les modèles `amanus.farm`, `amanus.species` et les règles `ir.rule` dès la Phase 1 avant tout autre module.

---

### 2. `amanus_livestock_herd` (Gestion du cheptel)
- **Objectif** : Gérer le cycle de vie complet des animaux individuellement et collectivement par lots, de l'entrée à la sortie définitive.
- **Fonctionnalités** :
  - Fiche individuelle (`amanus.animal`) : référence interne, boucles officielles/secondaires, QR/code-barres, espèce, race, sexe, naissance, statut (`planned`, `in_stock`, `quarantine`, `sold`, `transferred`, `deceased`, `culled`, `missing`), père/mère.
  - Lots collectifs (`amanus.herd.lot`) avec sous-lignes par espèce (`amanus.herd.lot.line`) pour isoler les données zootechniques en cas de lot mixte.
  - Assistant d'individualisation progressive (passage de N animaux d'un lot collectif vers N fiches individuelles sans double comptage).
  - Mouvements du cheptel (`amanus.animal.move`) : achat, naissance, transfert ferme/enclos, changement de lot, individualisation, sortie temporaire, vente, mortalité, réforme, disparition.
  - Pesées individuelles et collectives (`amanus.weighing`), calcul du gain de poids et du GMQ (P1) avec garde-fous statistiques.
  - Inventaires physiques du cheptel (`amanus.herd.inventory`) : théorique vs constaté, écarts, justification, validation.
  - Historique chronologique consolidé sur fiche animal et fiche lot.
- **Dépendances** : `amanus_livestock_core`.
- **Priorité** : **P0** (Généalogie vue arbre, GMQ avancé et QR/code-barres en **P1** ; rapports avancés en **P2**).
- **Complexité** : Très élevée (cœur transactionnel du produit).
- **Recommandation** : Utiliser des contraintes SQL et Python strictes garantissant qu'un animal individualisé ne peut jamais être comptabilisé simultanément dans un lot collectif.

---

### 3. `amanus_livestock_feeding` (Alimentation et nutrition)
- **Objectif** : Piloter les rations, les distributions alimentaires, la consommation des stocks et les coûts nutritionnels.
- **Fonctionnalités** :
  - Extension `product.template` pour le catalogue d'aliments (catégories, espèces cibles, valeurs nutritionnelles).
  - Bibliothèque de rations (`amanus.ration`, `amanus.ration.line`) par espèce, catégorie et phase (entretien, engraissement, gestation, lactation).
  - Affectation historisée des rations à un lot, sous-groupe ou animal (`amanus.ration.assignment`).
  - Calcul automatique des besoins théoriques selon les effectifs réels sur la période.
  - Enregistrement et validation des distributions (`amanus.feed.distribution`) distinguant quantité théorique, distribuée et consommée.
  - Génération automatique des sorties de stock (`stock.picking`) lors de la validation, avec blocage si stock insuffisant.
  - Gestion des pertes alimentaires et alertes prévisionnelles de rupture (jours de couverture).
  - Calcul des coûts alimentaires théoriques et réels historisés (prix d'achat à date).
- **Dépendances** : `amanus_livestock_herd`, `stock`, `product_expiry`.
- **Priorité** : **P0** (catalogue, rations lots, besoins théoriques, distributions, sorties stock) / **P1** (coûts, rations individuelles, pertes, alertes prévisionnelles).
- **Complexité** : Élevée.

---

### 4. `amanus_livestock_health` (Santé et suivi vétérinaire)
- **Objectif** : Centraliser le suivi sanitaire, les vaccinations, les traitements, les quarantaines, les délais d'attente et la gestion des médicaments.
- **Fonctionnalités** :
  - Dossiers et interventions sanitaires (`amanus.health.intervention`) individuels ou par lot.
  - Programmes vaccinaux configurables par espèce/catégorie et suivi des échéances/retards (`amanus.vaccination.program`).
  - Traitements (`amanus.treatment`) avec suivi des statuts, dosages, voies d'administration et consommation de médicaments (`stock.picking` avec lots et dates d'expiration via `product_expiry`).
  - Quarantaines (`amanus.quarantine`) avec mise à jour automatique du statut animal/lot et blocage des mouvements/ventes incompatibles.
  - Périodes d'attente sanitaire (`amanus.withdrawal.period`) post-traitement (lait, viande) avec alerte et blocage commercial.
  - Mortalités sanitaires (distinction mort-né vs né vivant puis décédé) et indicateurs vétérinaires.
- **Dépendances** : `amanus_livestock_herd`, `stock`, `product_expiry`.
- **Priorité** : **P0** (fiches, interventions, traitements, vaccins, mortalités) / **P1** (stocks médicaments, quarantaines, délais d'attente, alertes, coûts sanitaires).
- **Complexité** : Élevée.

---

### 5. `amanus_livestock_reproduction` (Reproduction et généalogie)
- **Objectif** : Gérer le cycle reproductif complet et exploiter la généalogie.
- **Fonctionnalités** :
  - Gestion des reproducteurs (actifs, inactifs, réformés) et indicateurs par reproducteur.
  - Saillies naturelles et inséminations artificielles (`amanus.breeding`) avec traçabilité semence/donneur.
  - Suivi et confirmation des gestations (`amanus.gestation`) avec calcul des dates prévisionnelles de mise bas selon l'espèce et alertes.
  - Mises bas et naissances simples/multiples (`amanus.birth`), distinction nés vivants / mort-nés, création automatique des nouveau-nés dans `amanus_livestock_herd` et liaison généalogique.
  - Suivi du sevrage (`amanus.weaning`) et affectation aux lots de croissance.
  - Arbre généalogique (ascendants, descendants, fratrie) et campagnes de reproduction (`amanus.breeding.campaign`) avec taux de gestation, prolificité, mortalité néonatale et sevrage.
- **Dépendances** : `amanus_livestock_herd`.
- **Priorité** : **P1** (P2 pour campagnes et analyses comparatives avancées).
- **Complexité** : Élevée.

---

### 6. `amanus_livestock_production` (Production animale)
- **Objectif** : Enregistrer, contrôler et valoriser les productions issues du cheptel (lait, viande, œufs, miel, laine, autres).
- **Fonctionnalités** :
  - Types de production configurables (`amanus.production.type`) par espèce, unité de mesure et critères qualité.
  - Enregistrement des productions individuelles et collectives (`amanus.production`), avec module dédié aux traites laitières (période matin/soir, rendements).
  - Contrôle qualité (`amanus.quality.check`) compatible Community (en attente, conforme, non conforme, déclassé, rejeté) — sans dépendre d'Enterprise `quality_control`.
  - Intégration automatique en stock (`stock.picking` + `stock.lot`) pour les lots conformes, avec traçabilité complète jusqu'à l'animal/lot d'origine.
  - Gestion des pertes et rejets de production.
- **Dépendances** : `amanus_livestock_herd`, `stock`, `product_expiry`. (Lien optionnel vers `amanus_livestock_health` pour vérifier les délais d'attente lait/viande).
- **Priorité** : **P1** (P2 pour coûts de production détaillés et analyses avancées).
- **Complexité** : Élevée.

---

### 7. `amanus_livestock_purchase` (Achats et approvisionnements)
- **Objectif** : Adapter le flux Achats Odoo aux achats d'animaux, d'aliments et de médicaments, et ajouter le circuit d'approbation interne.
- **Fonctionnalités** :
  - Demandes d'achat internes (`amanus.purchase.request`) et workflow d'approbation multi-critères (montant, catégorie, ferme, rôle) compatible Community.
  - Extension de `purchase.order` et `stock.picking` : rattachement à l'exploitation destinataire (`farm_id`).
  - Assistant d'entrée en cheptel lors de la validation d'une réception d'animaux (création fiches individuelles ou lot collectif avec coût d'acquisition).
  - Répartition des frais annexes (`stock_landed_costs` pour les stocks matériels + imputation sur les animaux/lots achetés).
  - Suivi des écarts commande / réception / facture.
- **Dépendances** : `amanus_livestock_herd`, `purchase_stock`, `stock_landed_costs`.
- **Priorité** : **P0** (flux achats animaux/aliments) / **P1** (demandes d'achat/approbation, frais annexes, écarts).
- **Complexité** : Moyenne.

---

### 8. `amanus_livestock_sale` (Ventes et commercialisation)
- **Objectif** : Adapter les ventes Odoo à la commercialisation des animaux (individuels, lots, ventes partielles, au poids) et des produits animaux, avec contrôles sanitaires.
- **Fonctionnalités** :
  - Extension `res.partner` (typologie clients élevage) et `sale.order` (`farm_id`).
  - Sélection sur ligne de commande/livraison : animaux individuels, lot complet ou **vente partielle de lot collectif**.
  - Tarification flexible : prix fixe, par tête, par lot, au kg réel (pesée à l'expédition recalculant la ligne).
  - Contrôles sanitaires avant validation de commande/livraison (blocage ou autorisation dérogatoire si quarantaine ou période d'attente active, via hook léger si `amanus_livestock_health` est installé).
  - Validation du bon de livraison déclenchant la sortie effective du cheptel (`status = sold`) et la décrémentation du lot sans perte d'historique.
- **Dépendances** : `amanus_livestock_herd`, `sale_stock`.
- **Priorité** : **P0** (ventes individuelles/lots/partielles/au poids, livraisons, facturation) / **P1** (contrôles sanitaires bloquants, acomptes, ventes produits).
- **Complexité** : Élevée.

---

### 9. `amanus_livestock_finance` (Gestion financière et rentabilité)
- **Objectif** : Consolider les coûts directs/indirects, calculer le coût de revient réel par animal/lot/production et mesurer la rentabilité.
- **Fonctionnalités** :
  - Configuration des plans analytiques Odoo 19 (`analytic`) : Exploitation, Espèce, Activité, Lot.
  - Moteur de calcul du coût de revient par animal et par lot (achat/naissance + frais annexes + alimentation + santé + main-d'œuvre + charges indirectes), avec proratisation propre lors de l'individualisation ou des ventes partielles (zéro double comptage).
  - Répartition des charges indirectes selon des clés configurables (effectif, poids, consommation, surface, manuel) avec traçabilité des écritures analytiques.
  - Coût de production unitaire (litre de lait, kg de viande, etc.).
  - Gestion budgétaire (`amanus.budget`) compatible Community : initial, révisé, engagé, réalisé, écarts.
  - Tableaux de rentabilité (marge brute/nette par exploitation, espèce, activité, campagne).
- **Dépendances** : `amanus_livestock_herd`, `account`, `analytic` (et intégration conditionnelle des coûts `feeding`, `health`, `production`, `purchase`, `sale`, `operations`).
- **Priorité** : **P0** (flux revenus/charges/factures via `account` natif) / **P1** (analytique, coûts de revient, répartition indirecte, rentabilité) / **P2** (budgets, comparaisons multi-campagnes).
- **Complexité** : Très élevée.

---

### 10. `amanus_livestock_operations` (Exploitations et opérations quotidiennes)
- **Objectif** : Gérer le personnel terrain, les tâches quotidiennes, les équipements et la maintenance par exploitation.
- **Fonctionnalités** :
  - Extension `hr.employee` : affectation à une ou plusieurs exploitations, fonctions élevage, historique des affectations (distinct des comptes `res.users`).
  - Extension `project.task` : tâches opérationnelles ponctuelles ou récurrentes liées à une ferme/enclos/lot avec validation par responsable.
  - Extension `maintenance.equipment` et `maintenance.request` (disponibles en Community) : rattachement aux exploitations, suivi préventif/correctif, pièces consommées et imputation des coûts.
- **Dépendances** : `amanus_livestock_core`, `hr`, `project`, `maintenance`.
- **Priorité** : **P1** (personnel, tâches, équipements) / **P2** (maintenance avancée et KPIs opérationnels).
- **Complexité** : Moyenne.

---

### 11. `amanus_livestock_reporting` (Reporting et pilotage)
- **Objectif** : Fournir les tableaux de bord consolidés et par profil, les rapports officiels PDF/Excel et les comparaisons multi-fermes.
- **Fonctionnalités** :
  - Tableaux de bord `spreadsheet_dashboard` : Direction générale (consolidé) + 6 vues profilées (Exploitation, Cheptel, Alimentation, Santé, Reproduction, Production, Commercial, Financier, Opérationnel).
  - Adaptation dynamique : n'affiche que les indicateurs des modules Amanus installés.
  - 12 rapports PDF QWeb structurés (en-tête société, logo, période, filtres appliqués, totaux, support RTL arabe).
  - Exportation Excel formatée (`xlsxwriter`) des rapports de synthèse.
  - Comparateur multi-exploitations, multi-espèces et multi-campagnes (P2).
- **Dépendances** : `amanus_livestock_core`, `amanus_livestock_herd`, `spreadsheet_dashboard`.
- **Priorité** : **P0** (tableau de bord général, effectifs, stocks, achats/ventes) / **P1** (tableaux de bord spécialisés, PDF, Excel) / **P2** (comparaisons avancées).
- **Complexité** : Moyenne.
