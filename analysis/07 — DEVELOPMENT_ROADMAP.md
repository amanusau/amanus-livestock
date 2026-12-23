# 07 — FEUILLE DE ROUTE DE DÉVELOPPEMENT (ROADMAP)

Ce document propose un découpage progressif en **5 phases opérationnelles** respectant les priorités **P0 / P1 / P2** du cahier des charges, les dépendances techniques entre modules et les jalons de validation.

---

## Vue d'ensemble du phasage

```mermaid
flowchart LR
    P1["Phase 1 : Socle<br/>(Core + Herd P0 + Admin P0)"] --> P2["Phase 2 : Modules P0<br/>(Achats/Ventes/Alim/Santé P0 + Dashboard P0)"]
    P2 --> P3["Phase 3 : Modules P1<br/>(Repro, Prod, Finance analytique, Opérations, RTL/PDF)"]
    P3 --> P4["Phase 4 : Modules P2<br/>(Budgets, Campagnes, Comparatifs avancés)"]
    P4 --> P5["Phase 5 : Intégration, Recette & MEP<br/>(Tests E2E, Charge, Formation, Prod)"]
```

*(Note : la Phase 5 intègre en réalité des jalons de test continus dès la fin de la Phase 2 pour sécuriser la livraison de la V1 P0 avant la V1 étendue P1.)*

---

## Phase 1 — Socle commun et fondations (P0)

**Objectif** : Mettre en place l'architecture technique, les référentiels, la sécurité multi-entreprises/multi-exploitations et le cœur du cheptel.

- **Modules concernés** : `amanus_livestock_core`, `amanus_livestock_herd` (périmètre P0).
- **Livrables** :
  - Environnements Git, Dev, Test (Odoo 19 Community + Enterprise) et CI.
  - Modèles `amanus.farm`, `amanus.enclosure`, `amanus.species`, `amanus.breed`.
  - Sécurité multi-entreprises + multi-exploitations (`allowed_farm_ids`, `ir.rule`), 13 profils utilisateurs, `amanus.audit.log`.
  - Modèles `amanus.animal`, `amanus.herd.lot`, `amanus.herd.lot.line`, `amanus.animal.move`, `amanus.weighing`, `amanus.herd.inventory`.
  - Assistant d'individualisation progressive et gestion des mortalités.
  - Paramétrage initial `l10n_ma` (MAD, ICE, plan comptable) et traductions FR de base.
- **Critère de sortie (Jalon J1)** : Scénarios `TCH001` à `TCH010` et `TAD001` à `TAD004` validés.

---

## Phase 2 — Modules P0 : Cœur opérationnel V1

**Objectif** : Rendre Amanus Livestock exploitable de bout en bout pour les processus vitaux d'une ferme (acheter, nourrir, soigner, suivre, vendre, facturer).

- **Modules concernés** :
  - `amanus_livestock_purchase` (P0 : fournisseurs, commandes, réceptions partielles, entrée cheptel, factures).
  - `amanus_livestock_sale` (P0 : clients, devis, commandes, vente individuelle/lot/partielle/poids, livraison -> sortie cheptel, facturation).
  - `amanus_livestock_feeding` (P0 : catalogue aliments, rations lots, besoins théoriques, distributions, sorties stock).
  - `amanus_livestock_health` (P0 : fiches sanitaires, interventions, traitements, vaccinations, mortalités).
  - `amanus_livestock_finance` (P0 : intégration `account` natif, revenus, charges, factures, règlements).
  - `amanus_livestock_reporting` (P0 : tableau de bord général, effectifs, stocks, achats/ventes).
- **Critère de sortie (Jalon J2 — V1 P0 opérationnelle)** : Scénario transversal 1 (achat/engraissement/individualisation/vente partielle) et Scénario transversal 2 (alimentation/stock) validés.

---

## Phase 3 — Modules P1 : V1 étendue (Technique, Production, Analytique & RTL)

**Objectif** : Enrichir la solution avec le suivi reproductif, les productions animales, la rentabilité analytique fine, la gestion opérationnelle et l'interface complète Arabe RTL.

- **Modules concernés** :
  - `amanus_livestock_herd` (P1 : GMQ avancé, généalogie visuelle, QR/codes-barres).
  - `amanus_livestock_feeding` (P1 : coûts alimentaires historisés, rations individuelles, pertes, alertes rupture prévisionnelles).
  - `amanus_livestock_health` (P1 : stocks médicaments/péremptions, quarantaines, délais d'attente, rappels, coûts sanitaires).
  - `amanus_livestock_reproduction` (P1 : reproducteurs, saillies, IA, gestations, mises bas, nouveau-nés, sevrage, indicateurs).
  - `amanus_livestock_production` (P1 : types configurables, traite laitière, autres productions, contrôle qualité Community, traçabilité stocks, pertes).
  - `amanus_livestock_purchase` & `sale` (P1 : demandes d'achat/approbation, frais annexes, blocages sanitaires sur ventes via ponts, acomptes, vente produits).
  - `amanus_livestock_finance` (P1 : plans analytiques, coût de revient animal/lot, héritage coûts sans doublon, répartition charges indirectes, rentabilité).
  - `amanus_livestock_operations` (P1 : personnel par ferme, tâches récurrentes, capacités bâtiments, équipements).
  - `amanus_livestock_reporting` & `core` (P1 : tableaux de bord spécialisés, centre de notifications `amanus.alert`, rapports PDF QWeb, exports Excel, interface Arabe RTL complète).
- **Critère de sortie (Jalon J3 — V1 étendue complète)** : Scénarios transversaux 3, 4 et 5 validés, tests RTL (`TAD008`) validés.

---

## Phase 4 — Modules P2 : Évolutions et pilotage avancé

**Objectif** : Déployer les fonctionnalités d'analyse avancée, de budgétisation et préparer l'extension vers de nouvelles espèces.

- **Périmètre** :
  - `amanus_livestock_finance` (P2 : gestion budgétaire `amanus.budget`, écarts, comparaisons multi-campagnes).
  - `amanus_livestock_reproduction` (P2 : campagnes de reproduction comparatives, analyses reproducteurs).
  - `amanus_livestock_production` (P2 : coût de production unitaire détaillé, analyses qualité/productivité).
  - `amanus_livestock_operations` (P2 : maintenance préventive/corrective avancée, KPIs opérationnels).
  - `amanus_livestock_reporting` (P2 : comparateur multi-exploitations normalisé).
  - Extensions futures d'espèces (Volailles, Apiculture, Lapins, Équidés) selon priorités marché.

---

## Phase 5 — Intégration, Tests, Recette et Mise en production

**Objectif** : Valider la qualité globale, la sécurité, la performance et transférer la maîtrise à Amanus.

1. **Tests d'intégration & cohérence des données** (Section 19.5) : vérification zéro double comptage, synchronisation stocks/cheptel/comptabilité.
2. **Tests de sécurité & isolation** : vérification multi-entreprises et multi-exploitations sur les 13 profils.
3. **Tests de compatibilité croisée** : exécution de la suite de tests sur **Odoo 19 Community** et **Odoo 19 Enterprise**.
4. **Tests de performance & charge** : simulation de volumes représentatifs (milliers d'animaux, historiques de pesées/traites, exports consolidés).
5. **Recette fonctionnelle** avec Amanus (PV de recette, traitement des réserves).
6. **Documentation, transfert de compétences & déploiement** : guides admin/utilisateur, procédures backup/restauration (RPO/RTO), mise en production contrôlée.
