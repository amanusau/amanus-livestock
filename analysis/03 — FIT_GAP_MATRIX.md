# 03 — MATRICE FIT & GAP DÉTAILLÉE (ODOO 19 COMMUNITY / ENTERPRISE)

Ce document présente l'évaluation exhaustive des **115 exigences fonctionnelles** listées dans la Partie 09 (section 18) du [Cahier des Charges Fonctionnel](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx), par rapport à **Odoo 19 Community** (référence) et **Odoo 19 Enterprise**.

## Légende de classification

| Code | Type | Signification |
|---|---|---|
| **FIT** | Natif | Disponible nativement dans Odoo 19 Community et couvrant intégralement le besoin métier |
| **CONFIG** | Configuration | Disponible nativement mais nécessitant un paramétrage fonctionnel |
| **ADAPT** | Adaptation | Fonctionnalité native existante nécessitant une extension/héritage Python/XML |
| **DEV** | Développement | Module ou fonctionnalité spécifique Amanus à créer |
| **THIRD** | Module tiers | Solution externe/OCA à étudier (non retenue par défaut sans audit) |
| **GAP** | Non couvert | Besoin non couvert par les solutions identifiées |
| **STUDY** | À étudier | Arbitrage ou analyse technique complémentaire nécessaire |

## Synthèse quantitative globale

| Classification | Nombre | % du total |
|---|---:|---:|
| **FIT** (Natif) | 14 | 12,2 % |
| **CONFIG** (Configuration) | 11 | 9,6 % |
| **ADAPT** (Adaptation) | 24 | 20,9 % |
| **DEV** (Développement spécifique) | 65 | 56,5 % |
| **THIRD** (Module tiers) | 0 | 0,0 % |
| **GAP** (Non couvert) | 0 | 0,0 % |
| **STUDY** (À étudier) | 1 | 0,9 % |
| **TOTAL** | **115** | **100,0 %** |

---

## 1. Socle fonctionnel (F001 – F010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **F001** | Multi-entreprises | `res.company` + `ir.rule` natifs | C & E | **FIT** | P0 | Faible | Isolation native stricte entre sociétés via `company_id`. Paramétrer les sociétés et règles de partage partenaires/articles. |
| **F002** | Multi-exploitations | Non couvert nativement (1 société = 1 ou N entrepôts sans notion de ferme) | C & E | **DEV** | P0 | Moyenne | Créer `amanus.farm` rattaché à `res.company` + `allowed_farm_ids` sur `res.users` + `ir.rule` transversales. |
| **F003** | Utilisateurs et permissions | `res.users`, `res.groups`, `ir.model.access.csv` | C & E | **CONFIG** | P0 | Moyenne | Configurer les 13 profils types via des groupes hiérarchiques Odoo et droits CRUD granulaires. |
| **F004** | Gestion des espèces | Absent nativement | C & E | **DEV** | P0 | Faible | Créer `amanus.species` (Ovins, Caprins, Bovins, Camelins + extensible) avec paramètres biologiques (durée gestation, catégories). |
| **F005** | Gestion des races | Absent nativement | C & E | **DEV** | P0 | Faible | Créer `amanus.breed` lié à `amanus.species`. |
| **F006** | Gestion des emplacements | `stock.warehouse` / `stock.location` pour le stockage matériel uniquement | C & E | **ADAPT** | P0 | Moyenne | Réutiliser `stock.warehouse`/`stock.location` pour les magasins et créer `amanus.enclosure` (bâtiments, étables, enclos, capacités) pour le cheptel. |
| **F007** | Gestion des documents | `ir.attachment` + Chatter `mail.thread` | C & E | **FIT** | P0 | Faible | Activer `mail.thread` sur tous les modèles Amanus. (`documents` est Enterprise mais non indispensable en V1). |
| **F008** | Historique | Chatter (`tracking=True`) trace les champs modifiés | C & E | **ADAPT** | P0 | Moyenne | Activer `tracking=True` + ajouter `amanus.audit.log` pour tracer les motifs obligatoires sur annulations et opérations sensibles. |
| **F009** | Alertes | `mail.activity` (rappels utilisateur) | C & E | **ADAPT** | P1 | Moyenne | S'appuyer sur `mail.activity` et ajouter un centre d'alertes unifié `amanus.alert` avec seuils configurables et statuts. |
| **F010** | Français et arabe (RTL) | Infrastructure i18n `.po` + RTL CSS natif Odoo | C & E | **ADAPT** | P1 | Moyenne | Traduire intégralement les modules Amanus (`fr.po`, `ar.po`) et adapter les templates QWeb PDF pour le rendu RTL. |

---

## 2. Module 01 — Gestion du cheptel (CH001 – CH012)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **CH001** | Fiche individuelle animal | Aucun modèle animal natif (`product.product` inadapté) | C & E | **DEV** | P0 | Élevée | Créer le modèle `amanus.animal` (référence interne, espèce, race, sexe, dates, poids, localisation, statut, parents). |
| **CH002** | Gestion collective par lot | `stock.lot` ne gère pas les effectifs multi-espèces ni la zootechnie | C & E | **DEV** | P0 | Élevée | Créer `amanus.herd.lot` + lignes par espèce (`amanus.herd.lot.line`) pour suivre séparément les espèces d'un même lot. |
| **CH003** | Individualisation progressive | Absent nativement | C & E | **DEV** | P0 | Très élevée | Assistant transactionnel créant N fiches `amanus.animal`, décrémentant l'effectif collectif et transférant les coûts sans doublon. |
| **CH004** | Multi-espèces | Absent nativement | C & E | **DEV** | P0 | Moyenne | Architecture pilotée par `amanus.species` permettant d'ajouter des espèces sans modifier le code du socle. |
| **CH005** | Identification officielle | Absent nativement | C & E | **DEV** | P0 | Faible | Champs distincts : référence interne, boucle officielle, boucle secondaire, QR/code-barres (unicité contrôlée par espèce/entreprise). |
| **CH006** | Mouvements des animaux | `stock.move` limité aux articles matériels | C & E | **DEV** | P0 | Élevée | Créer `amanus.animal.move` (achats, naissances, transferts inter-fermes/enclos, changements de lot, ventes, mortalités, réformes). |
| **CH007** | Historique individuel | Chatter seul insuffisant pour vue zootechnique consolidée | C & E | **DEV** | P0 | Moyenne | Onglet chronologique consolidant mouvements, pesées, santé, reproduction, production et ventes sur la fiche animal/lot. |
| **CH008** | Suivi du poids (pesées & GMQ) | Absent nativement | C & E | **DEV** | P0/P1 | Moyenne | Modèle `amanus.weighing` (P0) + calcul automatique gain de poids, GMQ et écarts objectifs (P1) avec garde-fous si données insuffisantes. |
| **CH009** | Généalogie | Absent nativement | C & E | **DEV** | P1 | Moyenne | Champs `father_id` / `mother_id` sur `amanus.animal` dès le socle + contrôles anti-boucles + vue arbre/descendants en P1. |
| **CH010** | Inventaire physique | `stock.quant` inventaire ne couvre pas les lots collectifs mixtes | C & E | **DEV** | P0 | Élevée | Modèle `amanus.herd.inventory` comparant effectif théorique vs réel par enclos/lot/espèce avec validation et trace d'ajustement. |
| **CH011** | Mortalité | Absent nativement | C & E | **DEV** | P0 | Moyenne | Opération dédiée actualisant statut (`deceased`), effectif du lot, historique sanitaire et valorisation économique. |
| **CH012** | Vente partielle de lot | Absent nativement | C & E | **DEV** | P0 | Élevée | Sélection d'une quantité sur lot collectif (et/ou d'individus) lors d'une vente avec décrémentation à la livraison validée. |

---

## 3. Module 02 — Alimentation et nutrition (AL001 – AL010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **AL001** | Catalogue des aliments | `product.template` + `uom` | C & E | **ADAPT** | P0 | Faible | Étendre `product.template` (`is_livestock_feed`, catégorie aliment, espèces cibles, valeurs nutritionnelles). |
| **AL002** | Bibliothèque de rations | Absent nativement (les nomenclatures `mrp.bom` ne conviennent pas aux rations journalières) | C & E | **DEV** | P0 | Moyenne | Créer `amanus.ration` + `amanus.ration.line` (aliments, quantités/jour, UoM, coût estimatif). |
| **AL003** | Rations par espèce | Absent nativement | C & E | **DEV** | P0 | Faible | Liaison `species_id` sur `amanus.ration` + filtrage contextuel. |
| **AL004** | Rations par catégorie | Absent nativement | C & E | **DEV** | P0 | Faible | Paramétrage phase/objectif/catégorie animale (entretien, engraissement, gestation, lactation, croissance). |
| **AL005** | Distribution alimentaire | Absent nativement | C & E | **DEV** | P0 | Moyenne | Créer `amanus.feed.distribution` (date, ferme, enclos/lot/animal, ration, quantités théoriques vs distribuées, validation). |
| **AL006** | Consommation théorique | Absent nativement | C & E | **DEV** | P0 | Moyenne | Moteur de calcul basé sur ration affectée × effectif réel sur la période (tenant compte des entrées/sorties). |
| **AL007** | Consommation réelle | Absent nativement | C & E | **DEV** | P0/P1 | Moyenne | Distinction explicite entre quantité théorique, quantité distribuée et consommation réelle corrigée. |
| **AL008** | Déduction automatique du stock | `stock.picking` / `stock.move` natif | C & E | **ADAPT** | P0 | Moyenne | La validation d'une distribution génère automatiquement un mouvement de sortie de stock depuis l'entrepôt de la ferme. |
| **AL009** | Coût alimentaire | Valorisation stock native insuffisante pour coût par animal/lot | C & E | **DEV** | P1 | Élevée | Calcul coût théorique vs réel historisé (prix d'achat au moment de la distribution) et imputation analytique par animal/lot. |
| **AL010** | Alertes de rupture | Règles de réapprovisionnement `stock.warehouse.orderpoint` | C & E | **ADAPT** | P1 | Moyenne | Compléter les seuils fixes Odoo par un calcul de jours de couverture restants selon les rations actives. |

---

## 4. Module 03 — Santé et suivi vétérinaire (SA001 – SA010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **SA001** | Dossier sanitaire animal | Absent nativement | C & E | **DEV** | P0 | Moyenne | Modèle `amanus.health.intervention` lié à `amanus.animal` (symptômes, diagnostic, vétérinaire, justificatifs). |
| **SA002** | Dossier sanitaire par lot | Absent nativement | C & E | **DEV** | P0 | Moyenne | Lien vers `amanus.herd.lot` (et gestion multi-espèces séparée au sein du lot). |
| **SA003** | Vaccinations | Absent nativement | C & E | **DEV** | P0/P1 | Moyenne | Programmes vaccinaux configurables par espèce/catégorie (P0 enregistrement, P1 échéances/rappels automatisés). |
| **SA004** | Traitements | Absent nativement | C & E | **DEV** | P0 | Moyenne | Modèle `amanus.treatment` (planifié, en cours, terminé, interrompu, dosage, voie, fréquence). |
| **SA005** | Quarantaine | Absent nativement | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.quarantine` mettant à jour le statut animal/lot et bloquant les ventes/mouvements incompatibles. |
| **SA006** | Gestion des médicaments | `product.template` + `stock` + `product_expiry` | C & E | **CONFIG** | P1 | Faible | Activer le suivi par lots et dates d'expiration (`product_expiry`) sur la catégorie Médicaments vétérinaires. |
| **SA007** | Périodes d'attente | Absent nativement | C & E | **DEV** | P1 | Élevée | Calcul date fin délai d'attente (lait/viande) par traitement et blocage/contrôle des ventes et productions. |
| **SA008** | Mortalité sanitaire | Absent nativement | C & E | **DEV** | P0 | Moyenne | Lien mortalité ↔ dossier sanitaire, distinction mort-né vs né vivant puis décédé, impact effectif et économique. |
| **SA009** | Coûts vétérinaires | `analytic` natif pour factures/mouvements | C & E | **ADAPT** | P1 | Moyenne | Imputation automatique des coûts de médicaments consommés et honoraires vétérinaires sur l'animal/lot concerné. |
| **SA010** | Alertes sanitaires | `mail.activity` | C & E | **ADAPT** | P1 | Moyenne | Cron générant alertes vaccins en retard, fins de traitement, fins de quarantaine/délai d'attente, péremptions médicaments. |

---

## 5. Module 04 — Reproduction et généalogie (RE001 – RE010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **RE001** | Gestion des reproducteurs | Absent nativement | C & E | **DEV** | P1 | Faible | Attributs reproducteur actif/inactif/réformé sur `amanus.animal` + compteurs de performance. |
| **RE002** | Saillie naturelle | Absent nativement | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.breeding` (femelle, mâle, date, exploitation, responsable, résultat). |
| **RE003** | Insémination artificielle | Absent nativement | C & E | **DEV** | P1 | Moyenne | Prise en charge insémination dans `amanus.breeding` (origine génétique, référence semence, intervenant). |
| **RE004** | Suivi de gestation | Absent nativement | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.gestation` avec calcul automatique date prévisionnelle de mise bas par espèce (modifiable). |
| **RE005** | Confirmation de gestation | Absent nativement | C & E | **DEV** | P1 | Faible | Workflow statuts gestation (suspectée, confirmée, non confirmée, interrompue, terminée) + méthode de contrôle. |
| **RE006** | Enregistrement des naissances | Absent nativement | C & E | **DEV** | P1 | Élevée | Modèle `amanus.birth` gérant naissances simples/multiples, mort-nés, création auto des nouveau-nés dans le cheptel. |
| **RE007** | Généalogie | Absent nativement | C & E | **DEV** | P1 | Moyenne | Navigation ascendants/descendants/fratrie et contrôle anti-consanguinité/cycles depuis le socle. |
| **RE008** | Suivi du sevrage | Absent nativement | C & E | **DEV** | P1 | Moyenne | Enregistrement du sevrage (date, poids, nouveau lot/emplacement) et chaînage historique naissance → sevrage. |
| **RE009** | Indicateurs reproductifs | Absent nativement | C & E | **DEV** | P1/P2 | Moyenne | Calcul taux gestation, mise bas, prolificité, mortalité néonatale, taux sevrage. |
| **RE010** | Campagnes de reproduction | Absent nativement | C & E | **DEV** | P2 | Moyenne | Modèle `amanus.breeding.campaign` regroupant saillies/naissances par période et permettant la comparaison inter-campagnes. |

---

## 6. Module 05 — Production animale (PR001 – PR010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **PR001** | Production laitière | Absent nativement | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.milk.collection` / `amanus.production` (traite par animal/lot, période matin/soir, quantité, qualité). |
| **PR002** | Production de viande | Absent nativement | C & E | **DEV** | P1 | Moyenne | Enregistrement des rendements/lots viande dans le cadre des activités autorisées. |
| **PR003** | Production d'œufs | Absent nativement | C & E | **DEV** | P1 | Faible | Type de production paramétrable (unités/plateaux) lié aux lots. |
| **PR004** | Production de miel | Absent nativement | C & E | **DEV** | P1 | Faible | Type de production paramétrable (kg/pots) par lot/rucher. |
| **PR005** | Production de laine | Absent nativement | C & E | **DEV** | P1 | Faible | Type de production paramétrable (tonte, kg, qualité). |
| **PR006** | Autres productions | Absent nativement | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.production.type` entièrement configurable (espèce, UoM, critères qualité). |
| **PR007** | Contrôle qualité | `quality_control` est **Enterprise uniquement** | C & E | **DEV** | P1 | Moyenne | Développer `amanus.quality.check` compatible Community (en attente, conforme, non conforme, déclassé, rejeté). |
| **PR008** | Traçabilité des lots | `stock.lot` natif pour traçabilité aval | C & E | **ADAPT** | P1 | Moyenne | Lier `stock.lot` produit à l'enregistrement `amanus.production` (animal/lot d'origine, ferme, contrôle qualité). |
| **PR009** | Pertes de production | `stock.scrap` natif | C & E | **ADAPT** | P1 | Faible | Déclaration des rejets/pertes avant ou après mise en stock avec motif et impact sur les indicateurs. |
| **PR010** | Stock de production | `stock` natif | C & E | **CONFIG** | P1 | Faible | Entrepôts/emplacements produits finis + génération automatique d'entrée en stock à la validation de production. |

---

## 7. Module 06 — Achats et approvisionnements (AC001 – AC010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **AC001** | Fournisseurs | `res.partner` natif | C & E | **FIT** | P0 | Faible | Fiches fournisseurs, conditions de paiement, historique achats, ICE (`l10n_ma`). |
| **AC002** | Demandes d'achat | `approvals` est **Enterprise** ; `purchase_requisition` couvre les appels d'offres, pas l'approbation interne multi-critères | C & E | **DEV** | P1 | Moyenne | Créer `amanus.purchase.request` avec circuit d'approbation configurable (montant, catégorie, ferme, rôle). |
| **AC003** | Commandes fournisseurs | `purchase.order` natif | C & E | **FIT** | P0 | Faible | Commandes, remises, taxes, statuts et conversion depuis demande approuvée. |
| **AC004** | Réceptions partielles | `stock.picking` natif | C & E | **FIT** | P0 | Faible | Gestion native des réceptions partielles et reliquats. |
| **AC005** | Factures fournisseurs | `account.move` (`in_invoice`) natif | C & E | **FIT** | P0 | Faible | Contrôle 3 voies natif (commande / réception / facture) et écarts. |
| **AC006** | Paiements fournisseurs | `account.payment` natif | C & E | **FIT** | P1 | Faible | Règlements totaux, partiels, acomptes, échéanciers et lettrage. |
| **AC007** | Achat d'animaux | `purchase.order` + `stock.picking` ne créent pas d'animaux/lots cheptel | C & E | **ADAPT** | P0 | Élevée | Étendre `purchase.order` / `stock.picking` : à la validation de réception, assistant créant les animaux individuels ou le lot collectif dans le cheptel. |
| **AC008** | Achat d'aliments | `purchase` + `stock` | C & E | **CONFIG** | P0 | Faible | Configuration des articles aliments et routes vers entrepôts aliments de l'exploitation. |
| **AC009** | Achat de médicaments | `purchase` + `stock` + `product_expiry` | C & E | **CONFIG** | P1 | Faible | Configuration suivi par lots et dates de péremption obligatoires à la réception. |
| **AC010** | Frais annexes | `stock_landed_costs` natif (pour articles stockés) | C & E | **ADAPT** | P1 | Moyenne | Utiliser `stock_landed_costs` pour les stocks matériels et ajouter l'imputation des frais annexes sur le coût d'acquisition des animaux/lots. |

---

## 8. Module 07 — Ventes et commercialisation (VE001 – VE012)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **VE001** | Clients | `res.partner` natif | C & E | **CONFIG** | P0 | Faible | Configurer catégories de clients (Particuliers, Éleveurs, Grossistes, Coopératives...) et conditions. |
| **VE002** | Devis | `sale.order` (devis) natif | C & E | **FIT** | P0 | Faible | Devis, dates de validité, impression PDF, envoi email. |
| **VE003** | Commandes clients | `sale.order` confirmée natif | C & E | **FIT** | P0 | Faible | Suivi des états de commande et facturation. |
| **VE004** | Vente individuelle | `sale.order.line` ne pointe pas vers `amanus.animal` | C & E | **ADAPT** | P0 | Moyenne | Ajouter sélection `animal_ids` sur ligne de commande/livraison et réservation de l'animal. |
| **VE005** | Vente collective | `sale.order.line` ne pointe pas vers `amanus.herd.lot` | C & E | **ADAPT** | P0 | Moyenne | Ajouter sélection `herd_lot_id` + espèce concernée sur ligne de commande. |
| **VE006** | Vente partielle de lot | Absent nativement | C & E | **DEV** | P0 | Élevée | Saisie quantité vendue sur lot collectif, décrémentation effectif à la livraison validée, conservation historique lot. |
| **VE007** | Vente au poids | Tarification au kg réel pesé au départ non gérée sur lot/animal | C & E | **DEV** | P0 | Moyenne | Support tarification par tête, par lot, au kg réel (poids pesé à l'expédition recalculant le total). |
| **VE008** | Livraison et sortie | `stock.picking` (livraison) | C & E | **ADAPT** | P0 | Moyenne | Validation du bon de livraison déclenchant automatiquement la sortie cheptel (`status = sold`) et les mouvements associés. |
| **VE009** | Facturation | `account.move` (`out_invoice`, `out_refund`) natif | C & E | **FIT** | P0 | Faible | Factures complètes, partielles sur livré, acomptes et avoirs. |
| **VE010** | Encaissements | `account.payment` natif | C & E | **FIT** | P1 | Faible | Paiements comptants, partiels, acomptes, lettrage client. |
| **VE011** | Restrictions sanitaires | Absent nativement | C & E | **DEV** | P1 | Moyenne | Contrôle bloquant (ou validation dérogatoire) si animal/lot en quarantaine ou en délai d'attente sanitaire. |
| **VE012** | Historique commercial | Historique `sale.order` par partenaire uniquement | C & E | **ADAPT** | P1 | Faible | Afficher l'historique des ventes sur les fiches animaux, lots et exploitations. |

---

## 9. Module 08 — Gestion financière et rentabilité (FI001 – FI010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **FI001** | Factures clients | `account.move` natif | C & E | **FIT** | P0 | Faible | Facturation client standard Odoo 19 Community. |
| **FI002** | Factures fournisseurs | `account.move` natif | C & E | **FIT** | P0 | Faible | Facturation fournisseur standard Odoo 19 Community. |
| **FI003** | Paiements | `account.payment` natif | C & E | **FIT** | P0 | Faible | Règlements, échéances, soldes restants. |
| **FI004** | Comptabilité générale | `account` + `l10n_ma` (Community) vs `account_accountant` (Enterprise) | C & E | **STUDY** | P0 | Moyenne | **À vérifier / arbitrer** : Community couvre journaux, écritures et plan comptable `l10n_ma`, mais pas le rapprochement bancaire avancé ni les états financiers légaux dynamiques (Enterprise). |
| **FI005** | Comptabilité analytique | `analytic` multi-plans natif Odoo 19 | C & E | **CONFIG** | P1 | Moyenne | Configurer les plans analytiques (Exploitation, Espèce, Activité, Lot) et modèles de distribution. |
| **FI006** | Coût par animal | Absent nativement | C & E | **DEV** | P1 | Très élevée | Consolidation coût d'achat/naissance + frais annexes + alimentation + santé + charges réparties + héritage lors de l'individualisation. |
| **FI007** | Coût par lot | Absent nativement | C & E | **DEV** | P1 | Élevée | Suivi cumulatif des coûts du lot et proratisation lors des ventes partielles ou individualisations sans double comptage. |
| **FI008** | Coût par exploitation | `analytic` natif ne répartit pas automatiquement les charges indirectes | C & E | **ADAPT** | P1 | Élevée | Moteur de répartition des charges indirectes selon clés configurables (effectif, poids, consommation, surface, manuel). |
| **FI009** | Budgets | `account_budget` non inclus dans Community standard | C & E | **DEV** | P2 | Moyenne | Modèle `amanus.budget` (initial, révisé, engagé, réalisé, écarts valeur/%) compatible Community. |
| **FI010** | Rentabilité | Absent nativement à la granularité élevage | C & E | **DEV** | P1/P2 | Élevée | Calcul marges brutes/nettes et coûts unitaires (L de lait, kg de viande) par espèce, lot, exploitation, campagne. |

---

## 10. Module 09 — Exploitations et opérations quotidiennes (OP001 – OP010)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **OP001** | Gestion des fermes | Absent nativement | C & E | **DEV** | P0 | Moyenne | Modèle `amanus.farm` (référence, adresse, responsable, espèces, activités, statut). |
| **OP002** | Bâtiments et enclos | Absent nativement | C & E | **DEV** | P0/P1 | Moyenne | Modèle `amanus.enclosure` (bâtiment, étable, bergerie, chèvrerie, enclos, espèces autorisées). |
| **OP003** | Capacités d'accueil | Absent nativement | C & E | **DEV** | P1 | Faible | Capacité max configurable, calcul effectif présent, taux d'occupation, alerte dépassement. |
| **OP004** | Personnel | `hr.employee` natif | C & E | **ADAPT** | P1 | Faible | Étendre `hr.employee` avec exploitation de rattachement, historique des affectations/fonctions élevage. |
| **OP005** | Tâches | `project.task` natif | C & E | **ADAPT** | P1 | Faible | Étendre `project.task` avec lien exploitation, enclos, lot et validation par responsable. |
| **OP006** | Tâches récurrentes | Récurrence native `project.task` + `mail.activity` | C & E | **CONFIG** | P1 | Faible | Paramétrer les tâches récurrentes (distribution, nettoyage, contrôle). |
| **OP007** | Équipements | `maintenance.equipment` natif en Community | C & E | **ADAPT** | P1 | Faible | Étendre `maintenance.equipment` avec exploitation, emplacement et imputation analytique. |
| **OP008** | Maintenance | `maintenance.request` natif en Community | C & E | **CONFIG** | P2 | Faible | Configurer types préventif/correctif, périodicités et rappels. |
| **OP009** | Coûts opérationnels | `analytic` | C & E | **ADAPT** | P1/P2 | Moyenne | Saisie coûts maintenance/interventions/pièces et imputation analytique sur exploitation. |
| **OP010** | Reporting exploitation | Absent nativement | C & E | **DEV** | P1 | Moyenne | Tableau de bord opérationnel (tâches en retard, occupation bâtiments, maintenances à venir). |

---

## 11. Module 10 & 11 — Reporting et Administration (RP001 – RP006, AD001 – AD005)

| ID | Besoin | Couverture Odoo 19 Community | Édition | Classif. | Priorité | Complexité | Justification & Recommandation |
|---|---|---|---|---|---|---|---|
| **RP001** | Tableau de bord direction | `spreadsheet_dashboard` natif | C & E | **DEV** | P0 | Élevée | Conception des indicateurs consolidés multi-exploitations et multi-modules. |
| **RP002** | Tableau de bord exploitation | `spreadsheet_dashboard` + vues Pivot/Graph | C & E | **DEV** | P0/P1 | Moyenne | Tableaux de bord filtrés par profil (exploitation, cheptel, santé, alimentation, finance, commercial). |
| **RP003** | Rapports PDF | Moteur QWeb PDF natif | C & E | **DEV** | P1 | Moyenne | Développement des 12 rapports PDF métier avec en-tête, filtres appliqués, totaux et compatibilité RTL. |
| **RP004** | Exports Excel | Export XLSX natif des listes/pivots | C & E | **ADAPT** | P1 | Moyenne | Ajouter générateurs XLSX formatés (`xlsxwriter`) pour les rapports officiels avec logo, période et totaux. |
| **RP005** | Comparaison multi-fermes | Absent nativement sur KPIs zootechniques | C & E | **DEV** | P2 | Moyenne | Vues comparatives normalisées (unités/périodes homogènes) entre fermes, espèces, campagnes. |
| **RP006** | Centre de notifications | `mail.activity` seul insuffisant | C & E | **DEV** | P1 | Moyenne | Modèle `amanus.alert` centralisé avec priorité, affectation responsable, statuts (Nouvelle/En cours/Traitée/Ignorée). |
| **AD001** | Gestion des rôles | `res.groups` + `ir.model.access.csv` | C & E | **CONFIG** | P0 | Moyenne | Paramétrage des 13 profils types et séparation consulter/créer/modifier/valider/approuver. |
| **AD002** | Restrictions par exploitation | Absent nativement | C & E | **DEV** | P0 | Élevée | Règles `ir.rule` transversales sur tous les modèles Amanus et modèles Odoo clés basées sur `allowed_farm_ids`. |
| **AD003** | Audit des opérations | Chatter natif sans motif ni log unifié | C & E | **DEV** | P0 | Moyenne | Modèle `amanus.audit.log` + assistant de motif obligatoire sur opérations sensibles (corrections inventaire, annulations, sorties quarantaine). |
| **AD004** | Interface française | Langue FR native Odoo | C & E | **CONFIG** | P0 | Faible | Fichiers `i18n/fr.po` complets sur tous les modules Amanus. |
| **AD005** | Interface arabe et RTL | Support arabe et RTL natif Odoo | C & E | **ADAPT** | P1 | Moyenne | Fichiers `i18n/ar.po` complets + adaptation CSS/QWeb PDF RTL et polices arabes serveur. |
