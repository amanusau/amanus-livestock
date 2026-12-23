# 08 — RISQUES ET RECOMMANDATIONS

Ce document recense les principaux risques fonctionnels, techniques, liés aux éditions Odoo 19 et organisationnels identifiés lors de l'analyse, ainsi que les recommandations associées.

---

## 1. Risques fonctionnels

| ID | Risque | Gravité | Recommandation |
|---|---|---|---|
| **RF-01** | **Double comptabilisation ou désynchronisation lors de l'individualisation progressive et des ventes partielles** (un animal compté à la fois en fiche individuelle et dans l'effectif collectif, ou coûts dupliqués). | **Critique** | Implémenter des transactions atomiques avec contraintes SQL/Python vérifiant la conservation stricte de l'effectif total et transférant une quote-part explicite des coûts du lot vers les fiches individualisées. |
| **RF-02** | **Double comptabilisation comptable vs analytique** (coûts d'achat animaux, alimentation, médicaments saisis en facture fournisseur ET imputés une seconde fois en coût de revient). | **Critique** | Définir un modèle unique de source de vérité financière : les factures et sorties de stock alimentent les plans analytiques `analytic`, et le moteur de coût de revient lit ces écritures sans générer d'écritures comptables parallèles redondantes. |
| **RF-03** | **Ambiguïté sur la valorisation biologique du cheptel en comptabilité générale** (naissances, croît, mortalités : immobilisation/stock biologique vs charges/produits). | **Élevée** | Arbitrer dès la Phase 2 avec un expert-comptable marocain le traitement comptable des naissances et mortalités (suivi purement analytique/extra-comptable en V1 vs écritures d'inventaire en comptabilité générale). |
| **RF-04** | **Contournement des blocages sanitaires** (vente ou traite d'un animal en quarantaine ou en délai d'attente). | **Élevée** | Implémenter un contrôle bloquant côté serveur (`@api.constrains` / surcharge validation livraison et production) avec journalisation obligatoire dans `amanus.audit.log` en cas de dérogation autorisée. |
| **RF-05** | **Périmètre V1 surchargé** : plusieurs fonctionnalités complexes (calculs de coûts P1, quarantaines P1, RTL P1, reproduction P1) sont parfois attendues dès le lancement initial. | **Élevée** | Respecter strictement le découpage **V1 P0** (socle opérationnel) suivi d'une **V1.1 P1** rapprochée, validé par jalons. |

---

## 2. Risques techniques et de performance

| ID | Risque | Gravité | Recommandation |
|---|---|---|---|
| **RT-01** | **Dégradation des performances sur gros volumes** (milliers d'animaux, historiques de pesées/traites quotidiens, calculs agrégés de GMQ et de coûts). | **Élevée** | Indexer les clés de recherche (`farm_id`, `species_id`, `lot_id`, `state`, `date`), éviter les champs `compute` non stockés sur de grandes listes, utiliser des vues SQL PostgreSQL matérialisées ou des agrégations périodiques pour les tableaux de bord. |
| **RT-02** | **Complexité des règles de sécurité multi-exploitations (`ir.rule`)** sur les modèles natifs Odoo (`stock.picking`, `purchase.order`, `sale.order`). | **Élevée** | Centraliser la logique `allowed_farm_ids` dans `amanus_livestock_core`, prévoir un groupe de contournement Direction/Admin et tester systématiquement chaque profil (13 profils) par tests automatisés. |
| **RT-03** | **Désinstallation accidentelle d'un module optionnel** entraînant la suppression des tables et de l'historique client. | **Élevée** | Utiliser des drapeaux d'activation métier dans `res.config.settings` pour activer/désactiver les fonctionnalités côté interface tout en conservant les modules installés et l'historique intact. |
| **RT-04** | **Rendu Arabe RTL sur les rapports PDF QWeb** (inversion de colonnes, alignement chiffres/unités, polices manquantes sur serveur Linux). | **Moyenne** | Installer les polices arabes adaptées (`fonts-noto`, `fonts-dejavu`), utiliser les classes RTL natives Bootstrap/Odoo et tester chaque rapport PDF en FR et AR dès sa création. |

---

## 3. Risques liés aux éditions Odoo 19 (Community vs Enterprise)

| ID | Risque | Gravité | Recommandation |
|---|---|---|---|
| **RE-01** | **Limites comptables de Community (`account`)** : absence de rapprochement bancaire automatisé, OCR, et états financiers dynamiques (`account_accountant`). | **Élevée** | Valider avec Amanus si les clients cibles se contentent de la facturation + journaux + `l10n_ma` de Community ou si certains clients auront besoin d'Enterprise (`account_accountant`) pour la comptabilité avancée. |
| **RE-02** | **Absence de `quality_control`, `approvals`, `planning`, `documents` et `stock_barcode` en Community**. | **Moyenne** | Développer des équivalents légers et autonomes dans les modules Amanus (contrôle qualité production, approbation achats, alertes) sans jamais dépendre des modules Enterprise. |
| **RE-03** | **Dérive de compatibilité entre Community et Enterprise** lors des évolutions. | **Moyenne** | Exécuter la suite de tests CI sur les deux éditions avant toute livraison. |

---

## 4. Risques organisationnels et projet

| ID | Risque | Gravité | Recommandation |
|---|---|---|---|
| **RO-01** | **Spécificités métier terrain non tranchées** (clés de répartition des charges indirectes, règles exactes d'arrondi de vente au poids, circuits de validation). | **Élevée** | Lever les points ouverts (voir [10 — OPEN_QUESTIONS.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/10%20%E2%80%94%20OPEN_QUESTIONS.md)) en Phase 2 avant de coder. |
| **RO-02** | **Utilisation de modules tiers (OCA / App Store)** non portés ou instables sur Odoo 19.0. | **Moyenne** | N'intégrer aucun module tiers en V1 sans audit préalable du code, de la licence (LGPLv3 compatible) et de la disponibilité confirmée en branche `19.0`. |
