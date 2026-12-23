# 01 — ANALYSE GÉNÉRALE DU PROJET AMANUS LIVESTOCK

**Document de référence analysé** : [CAHIER DES CHARGES FONCTIONNEL.docx](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx) (Version 1.0 — 187 pages, 26 sections)  
**Plateforme cible** : Odoo 19 Community (référence initiale) avec compatibilité garantie Odoo 19 Enterprise  
**Devise & Langues de référence** : MAD (Dirham marocain) — Français et Arabe (support RTL)

---

## 1. Compréhension du produit

**Amanus Livestock** est un progiciel de gestion intégré (ERP) verticalisé pour le secteur de l'élevage et de la production animale au Maroc. L'ambition du produit n'est pas de fournir un simple outil de suivi zootechnique isolé, mais une plateforme unifiée reliant :

- **Le pilotage technique et zootechnique** : gestion du cheptel (individuel et collectif par lots, avec individualisation progressive), alimentation/nutrition, santé/suivi vétérinaire, reproduction/généalogie et productions animales (lait, viande, œufs, miel, laine, etc.).
- **La chaîne logistique et commerciale** : achats et approvisionnements (animaux, aliments, médicaments, équipements), gestion des stocks multi-entrepôts/multi-sites, ventes individuelles, collectives ou partielles (avec vente au poids et blocages sanitaires).
- **La performance économique et la gouvernance** : comptabilité générale et analytique, calcul du coût de revient par animal/lot/production, répartition des charges directes et indirectes, rentabilité par espèce/exploitation/campagne, gestion opérationnelle (tâches, personnel, équipements, maintenance) et sécurité multi-entreprises / multi-exploitations.

Le produit doit être **modulaire et activable à la carte** selon les activités de chaque client, tout en reposant sur un **socle commun** garantissant l'intégrité des données, la traçabilité de bout en bout et l'extensibilité future vers de nouvelles espèces (volailles, apiculture, lapins, équidés).

---

## 2. Objectifs du projet

Les objectifs stratégiques et opérationnels issus du cahier des charges sont :

1. **Centraliser** les données des animaux, des lots et des exploitations dans un référentiel unique.
2. **Suivre l'intégralité du cycle de vie** des animaux (achat/naissance → mouvements → engraissement/reproduction/production → réforme/décès/vente).
3. **Maîtriser l'alimentation et la santé** (rations théoriques vs distributions réelles, stocks d'aliments et médicaments, quarantaines, délais d'attente sanitaire).
4. **Tracer la reproduction et la généalogie** (saillies, inséminations, gestations, mises bas, nouveau-nés, mort-nés, sevrage, campagnes).
5. **Suivre les productions animales** et leur contrôle qualité jusqu'à la mise en stock et la commercialisation.
6. **Mesurer la rentabilité réelle** par animal, lot, espèce, activité, exploitation et campagne, sans double comptabilisation entre flux opérationnels et écritures comptables.
7. **Garantir l'isolation des données** en environnement multi-entreprises et multi-exploitations (accès consolidé pour la direction, cloisonné pour les responsables locaux).
8. **Supporter le marché marocain** (devise MAD, localisation comptable marocaine, interface bilingue Français / Arabe RTL).

---

## 3. Périmètre fonctionnel

### 3.1. Périmètre inclus (11 domaines)

| N° | Domaine fonctionnel | Nature dans l'architecture cible |
|---|---|---|
| 01 | **Gestion du cheptel** | Socle obligatoire (cœur métier spécifique) |
| 02 | **Alimentation et nutrition** | Module métier optionnel |
| 03 | **Santé et suivi vétérinaire** | Module métier optionnel (suivi sanitaire de base en V1 P0) |
| 04 | **Reproduction et généalogie** | Module métier optionnel (liens de parenté prévus dès le socle) |
| 05 | **Production animale** | Module métier optionnel activable par type de production |
| 06 | **Achats et approvisionnements** | Socle / Adaptation Odoo `purchase` + `stock` |
| 07 | **Ventes et commercialisation** | Socle / Adaptation Odoo `sale_management` + `stock` |
| 08 | **Gestion financière et rentabilité** | Socle (`account` + `analytic`) + Moteur analytique élevage |
| 09 | **Exploitations et opérations quotidiennes** | Socle géo/fermes + Module optionnel opérations/maintenance |
| 10 | **Reporting et pilotage** | Transversal (tableaux de bord par profil, exports PDF/Excel, alertes) |
| 11 | **Administration, sécurité et traçabilité** | Socle obligatoire (multi-sociétés, multi-fermes, audit, FR/AR RTL) |

### 3.2. Espèces ciblées

- **V1 (prioritaires)** : Ovins, Caprins, Bovins, Camelins.
- **Évolutions futures** : Volailles, Apiculture, Lapins, Équidés, autres espèces configurables.

### 3.3. Périmètre exclu de la V1

Conformément aux sections 1.8 et 22.5 du cahier des charges, sont **explicitement exclus** de la V1 :
- Gestion des cultures agricoles, pâturages, parcours de transhumance et points d'eau.
- Gestion industrielle des abattoirs et transformation agroalimentaire avancée.
- Paie complète et déclarations sociales.
- Intelligence artificielle prédictive.
- Intégrations réglementaires externes garanties (ex. systèmes ONSSA).
- Mode hors connexion complet (offline).

---

## 4. Enjeux fonctionnels majeurs

1. **Modèle hybride Animal individuel / Lot collectif & Individualisation progressive** :
   - C'est l'enjeu structurant n°1. Un lot peut contenir des animaux gérés collectivement (quantité pure) dont une partie est progressivement individualisée (ex. 30 sur 100), ou vendue partiellement, ou transférée, tout en maintenant un effectif exact sans double comptage et en conservant la continuité des coûts historiques.
   - Odoo `stock.lot` (numéros de lot/série) ne gère pas nativement la dualité *fiche zootechnique individuelle vs effectif collectif multi-espèces* ni l'héritage analytique lors de l'individualisation. Un modèle métier dédié (`amanus.animal` / `amanus.herd.lot`) synchronisé avec les emplacements et mouvements est indispensable.

2. **Cohérence Stock / Cheptel / Comptabilité (zéro double comptabilisation)** :
   - Les animaux achetés ou vendus impactent simultanément les achats/ventes Odoo, la valorisation/comptabilité et le cheptel. Les naissances, mortalités et individualisations modifient l'effectif sans passer par une facture. Il faut définir clairement la frontière entre le **cheptel biologique** (modèle métier Amanus) et le **stock matériel** (aliments, médicaments, produits finis gérés dans Odoo `stock`).

3. **Règles sanitaires bloquantes sur les flux commerciaux** :
   - Un animal en quarantaine ou sous délai d'attente post-traitement (lait, viande) doit déclencher un blocage ou une demande d'autorisation spécifique avant toute vente, livraison ou mise en production commercialisable.

4. **Multi-entreprises ET Multi-exploitations (2 niveaux d'isolation)** :
   - Odoo gère nativement le multi-entreprises (`res.company`). Le besoin **multi-exploitations** (plusieurs fermes au sein d'une même `res.company`, avec des responsables locaux cloisonnés à 1 ou N fermes et une direction consolidée) nécessite une couche de sécurité transversale dédiée (`amanus.farm` + `ir.rule` sur tous les modèles Amanus et certains modèles Odoo comme entrepôts/commandes/mouvements).

5. **Compatibilité stricte Community / Enterprise** :
   - Odoo 19 Community ne dispose ni de `account_accountant` (comptabilité avancée/rapprochement bancaire/budgets), ni de `quality_control`, ni de `planning`, ni de `documents`, ni de `approvals`, ni de `stock_barcode`. Les modules Amanus doivent donc fonctionner sur Community sans aucune dépendance bloquante à ces modules Enterprise, tout en restant installables et exploitables sous Enterprise.

---

## 5. Faisabilité générale

**Verdict : Faisabilité élevée**, sous réserve d'une architecture claire séparant les objets natifs Odoo des modèles zootechniques Amanus.

- **Taux de couverture natif / configurable Odoo 19 Community** : élevé sur les fonctions transversales génériques (Contacts, Achats de base, Ventes de base, Facturation, Stocks matériels, Projets/Tâches, Maintenance de base, Employés, Multi-sociétés, Chatter/Pièces jointes, Traductions/RTL, Tableaux de bord Spreadsheet).
- **Cœur zootechnique (Cheptel, Alimentation, Santé, Reproduction, Production, Coût de revient animal/lot)** : quasi-intégralement spécifique à développer en modules Amanus, car Odoo 19 Community ne possède aucun concept natif d'animal, de généalogie, de ration animale, de gestation ou de traite laitière.
- **Points de vigilance** : la profondeur du module Comptabilité en Community (vs Enterprise), la gestion des contrôles qualité et circuits d'approbation absents de Community, et le dimensionnement de la V1 (certains éléments classés P0 ou P1 nécessitent des arbitrages pour tenir un délai réaliste).

---

## 6. Recommandations stratégiques initiales

1. **Ne pas détourner `product.product` / `stock.lot` pour modéliser les animaux individuels en tant que fiches zootechniques principales** : créer un modèle métier dédié (`amanus.animal` et `amanus.herd.lot`) lié optionnellement aux articles génériques Odoo (par espèce/catégorie) lors des flux d'achat et de vente. Cela évite l'explosion du catalogue articles et préserve des performances optimales même avec des dizaines de milliers d'animaux.
2. **Utiliser `stock` natif d'Odoo 19 Community pour les consommables et produits** : aliments, médicaments (avec `product_expiry` pour les dates de péremption et lots) et produits animaux (lait, œufs, miel, laine).
3. **S'appuyer sur la comptabilité analytique multi-plans d'Odoo 19 (`analytic`)** pour tracer les coûts par exploitation, espèce, activité et lot, complétée par un moteur de répartition analytique Amanus pour les charges indirectes et le coût de revient individuel.
4. **Encapsuler les règles d'isolation multi-exploitations dans le socle (`amanus_livestock_core`)** dès la Phase 1 afin qu'aucun module aval n'ait à réinventer les droits par ferme.
5. **Respecter la priorisation P0 / P1 / P2** : sécuriser un socle V1 P0 robuste (Cheptel + Achats/Ventes animaux + Stocks + Suivi sanitaire & alimentaire de base + Administration multi-fermes) avant d'activer la Reproduction complète, la Production laitière/avancée et le Calcul analytique fin.
6. **Éviter les modules tiers non audités** (OCA ou Odoo Apps) en V1 tant que leur portage officiel sur **Odoo 19.0**, leur licence (LGPL/AGPL) et leur compatibilité Community/Enterprise ne sont pas formellement validés.
