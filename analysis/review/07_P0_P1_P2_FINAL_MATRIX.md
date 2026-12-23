# 07 — MATRICE UNIQUE DE PRIORISATION P0 / P1 / P2

Cette matrice résout les incohérences relevées entre les documents initiaux et constitue la **référence unique de priorisation** alignée sur la Partie 05 (section 14) du [Cahier des Charges Fonctionnel](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/Documents%20fonctionnel/CAHIER%20DES%20CHARGES%20FONCTIONNEL.docx).

---

## 1. Arbitrages de cohérence appliqués

1. **Santé de base (P0) vs Blocages sanitaires / Quarantaine / Délais d'attente (P1)** : conformément aux sections 14.5 et 14.9 du CDC, la V1.0 (P0) couvre les fiches sanitaires, interventions, traitements, vaccinations et mortalités ; la quarantaine (`SA005`), les délais d'attente (`SA007`), les stocks de médicaments/péremptions (`SA006`) et les blocages commerciaux (`VE011`) sont en **P1**.
2. **Ventes au poids (`VE007`)** : absente du tableau 14.9 mais présente en 18.10 ; classée **P0 recommandé** (critique pour l'engraissement ovin/bovin au Maroc), sous réserve de confirmation d'Amanus.
3. **Comptabilité générale (P0) vs Analytique & Coûts (P1) vs Budgets (P2)** : strictement séparés selon 14.10.
4. **Langues** : Français **P0** (langue de base), Arabe et RTL complet **P1** (conforme 14.13).

---

## 2. Matrice consolidée par domaine

| Domaine | P0 — Indispensable V1.0 | P1 — V1.1 Étendue | P2 — Évolutions futures |
|---|---|---|---|
| **Socle & Admin** (`core`) | Multi-entreprises, exploitations, sites/enclos de base, espèces/races, utilisateurs, 13 profils, séparation données, documents (Chatter), audit opérations sensibles, paramètres généraux, interface **FR**. | Capacités bâtiments & alertes dépassement, centre de notifications (`amanus.alert`), circuits avancés de validation, interface **Arabe & RTL complet**. | Extensions futures d'espèces (volailles, apiculture, lapins, équidés). |
| **Cheptel** (`herd`) | Animaux individuels, lots mixtes (`lot.line`), identification interne/officielle, effectifs, entrées/sorties, mouvements, individualisation progressive, statuts, pesées, historique, inventaire physique, mortalité. | Calcul GMQ & courbes pondérales, généalogie visuelle (ascendants/descendants), identification QR / code-barres. | Rapports avancés de performance pondérale. |
| **Alimentation** (`feeding`) | Catalogue aliments, stocks alimentaires, entrées/sorties, UoM, création rations, affectation aux lots, calcul besoins théoriques, distributions. | Coûts alimentaires historisés, rations individuelles, pertes alimentaires, alertes rupture prévisionnelles, dates d'expiration, analyse consommations. | Comparaison performances alimentaires, analyses nutritionnelles avancées. |
| **Santé** (`health`) | Fiches sanitaires individuelles et par lot, interventions, traitements, vaccinations, historique sanitaire, mortalités. | Gestion stock médicaments & péremptions, **quarantaines**, **périodes d'attente**, rappels vaccination, alertes traitement, coûts sanitaires. | Statistiques et analyses comparatives sanitaires avancées. |
| **Reproduction** (`reproduction`) | *(Liens `father_id` / `mother_id` prévus dans le modèle `amanus.animal` dès le socle).* | Reproducteurs, saillies, IA, suivi & confirmation gestations, dates prévisionnelles, mises bas, nouveau-nés, mort-nés, sevrage, historique & indicateurs de base. | Campagnes de reproduction, statistiques et performances reproducteurs avancées. |
| **Production** (`production`) | — | Types configurables, enregistrement productions, traite laitière, intégration stock, traçabilité lots, **contrôle qualité (Community)**, pertes de production. | Coûts de production détaillés, analyse par animal, qualité/productivité avancées. |
| **Achats** (`purchase`) | Fournisseurs, produits achetés, commandes, réceptions partielles/complètes, entrée cheptel après validation, factures fournisseurs. | Paiements fournisseurs, **demandes d'achat & approbation**, frais annexes (`stock_landed_costs` + cheptel), écarts réception/facture. | Reporting avancé des fournisseurs. |
| **Ventes** (`sale`) | Clients, devis, commandes, vente individuelle/lot/partielle, sortie cheptel à la livraison, facturation, *vente au poids (`VE007` — P0 recommandé à confirmer)*. | Paiements & acomptes, vente des produits issus de la production, **contrôles sanitaires avant vente**, tarifs spécifiques clients. | Analyse des marges commerciales avancée. |
| **Finance** (`finance` / `account`) | Revenus, charges, factures clients/fournisseurs, règlements, intégration comptable Odoo (`account` + `l10n_ma`). | Axes analytiques principaux (`analytic`), coût d'acquisition, coût alimentaire/sanitaire, répartition charges indirectes, rentabilité par ferme/lot. | Gestion budgétaire (`amanus.budget`), analyse financière avancée, comparaisons inter-campagnes. |
| **Opérations** (`operations`) | *(Exploitations et emplacements couverts dans `core` P0).* | Personnel par ferme (`hr`), tâches & récurrences (`project`), équipements (`maintenance`). | Maintenance préventive/corrective avancée, KPIs opérationnels. |
| **Reporting** (`reporting`) | Tableau de bord général, suivi effectifs, stocks, achats et ventes. | Tableaux de bord spécialisés (santé, repro, prod, opé, finance), centre de notifications, exports **PDF** et **Excel**. | Comparaison multi-exploitations normalisée, analyses avancées. |
