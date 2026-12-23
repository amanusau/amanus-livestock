# D2.6 — CAHIER DE RECETTE ET PLAN DE TESTS

Ce document définit la stratégie de tests et les cas de tests obligatoires pour la validation fonctionnelle, technique, sécuritaire et de performance d'**Amanus Livestock** sur **Odoo 19 Community** et **Enterprise**.

---

## 1. Hypothèses de volumétrie cible (`Q-11` — à valider par tests de charge)

| Profil | Animaux actifs | Exploitations | Utilisateurs simultanés | Objectif indicatif temps de réponse *(hypothèse à tester)* |
|---|---:|---:|---:|---|
| **Petit** (Éleveur individuel) | ≤ 1 000 | 1 | 1 – 5 | Ouverture fiche < 1 s ; Rapports < 3 s |
| **Moyen** (Exploitation structurée) | 1 000 – 15 000 | 2 – 5 | 5 – 20 | Ouverture fiche < 1,5 s ; Rapports < 5 s |
| **Grand groupe** (Multi-fermes) | 15 000 – 100 000+ | 5 – 20+ | 20 – 60 | Ouverture fiche < 2 s ; Consolidés < 10 s |

*(Ces seuils constituent des hypothèses de dimensionnement à valider en Phase 5, et non des capacités déjà garanties.)*

---

## 2. Cas de tests structurés (Unitaires, Fonctionnels, Intégration, Sécurité, Performance, C/E)

### A. Tests unitaires & Invariants de conservation (Effectifs et Coûts)

| ID | Objectif | Préconditions | Données de test | Étapes | Résultat attendu | Critère d'acceptation | Priorité |
|---|---|---|---|---|---|---|---|
| **TU-01** | Conservation effectifs lors d'individualisation sur lot mixte | Lot `LOT-01` actif | `line 1`: 60 ovins ; `line 2`: 20 caprins | Individualiser 20 ovins sur `line 1` | 20 fiches `amanus.animal` créées ; `line 1.current_qty = 40` ; `line 2.current_qty = 20` | Total ovins = 60, caprins = 20 ; zéro double comptage | **P0** |
| **TU-02** | Conservation hybride des coûts à l'individualisation (`Q-06`) | `line 1` avec 60 ovins, coût acquisition 60 000 MAD + alim 6 000 MAD | Individualiser 20 ovins | Exécuter `action_individualize(20)` | Chaque animal reçoit `1 100 MAD` ; `line 1` conserve `44 000 MAD` | $\Delta C_{\text{lot}} + \sum \Delta C_{\text{animal}} = 0$ exact | **P1** |
| **TU-03** | Conservation des coûts lors de vente partielle | `line 1` : 40 ovins, coût 44 000 MAD | Vendre 10 ovins | Valider livraison sortie de 10 ovins | COGS vente = `11 000 MAD` ; `line 1` restant = `30` têtes / `33 000 MAD` | Somme COGS + restant = `44 000 MAD` | **P1** |
| **TU-04** | Calcul GMQ avec données insuffisantes | Animal avec 1 seule pesée | Pesée J0 = 25 kg | Consulter `gmq_kg_day` | Retourne `False` / non calculable (aucune valeur trompeuse) | Pas de division par zéro ni GMQ fictif | **P1** |
| **TU-05** | Blocage généalogie circulaire | Animal A créé | Assigner `father_id = A` | Sauvegarder fiche | `ValidationError` levée | Enregistrement refusé | **P0** |

### B. Tests fonctionnels & d'intégration (E2E)

| ID | Objectif | Préconditions | Données de test | Étapes | Résultat attendu | Critère d'acceptation | Priorité |
|---|---|---|---|---|---|---|---|
| **TI-01** | Cycle Ovin P0 : Achat → Lot → Alimentation → Vente au poids (`VE007`) | Ferme A configurée, fournisseur, client | Achat 100 ovins (1 000 MAD/tête), 500 kg aliment, vente 20 têtes à 65 MAD/kg | 1. Réceptionner 100 ovins 2. Distribuer 500 kg aliment 3. Vendre 20 têtes, peser `830 kg` au BL 4. Valider BL et facturer | Lot à 80 têtes ; stock aliment -500 kg ; facture vente = `53 950 MAD` | Cohérence cheptel, stock et facture | **P0** |
| **TI-02** | Distribution multi-lots et retour stock (`DEC-09`) | Stock aliment : `Lot A` (300 kg), `Lot B` (300 kg) FIFO | Distribution 500 kg puis retour 50 kg | 1. Valider distribution 500 kg 2. Enregistrer retour 50 kg sur `Lot B` | `Lot A` consommé = 300 kg ; `Lot B` net = 150 kg | `net_qty_by_lot` exact sur `stock.move.line` | **P0/P1** |
| **TI-03** | Blocage sanitaire et dérogation tracée (`Q-07`) | Vente + Santé + pont `sale_health` | Animal sous délai d'attente 5 j | 1. Tenter vente sans dérogation 2. Accorder dérogation Direction avec motif | 1. Bloqué 2. Autorisé + trace dans `amanus.audit.log` | Blocage par défaut + motif obligatoire en dérogation | **P1** |
| **TI-04** | Répartition charges indirectes (`Q-08`) | `finance` P1 actif, 2 lots actifs (60/40 poids vif) | Facture électricité 10 000 MAD | Exécuter `allocate_indirect_costs()` au poids vif | Lot 1 : `6 000 MAD` ; Lot 2 : `4 000 MAD` | Somme répartie = 10 000 MAD, 0 doublon | **P1** |
| **TI-05** | Cycle Reproduction & Production laitière | Vache laitière, saillie, traite | Gestation → veau ; traite 450 L conforme | 1. Valider naissance 2. Valider traite + contrôle qualité | Veau créé avec parents ; 450 L en stock lot | Généalogie et stock production exacts | **P1** |

### C. Tests de sécurité, Multi-company, Multi-farm, Performance, Non-régression & Compatibilité C/E

| ID | Type | Objectif & Étapes | Résultat attendu & Critère d'acceptation | Priorité |
|---|---|---|---|---|
| **TS-01** | **Multi-company** | Connecter utilisateur Société A et tenter lecture/RPC sur enregistrements Société B | Accès refusé (`AccessError` / 0 résultat) | **P0** |
| **TS-02** | **Multi-farm** | Connecter Resp. Ferme Marrakech (`allowed_farm_ids = [Marrakech]`) et consulter cheptel, `stock.picking`, `purchase.order`, `sale.order` de Ferme Agadir | 0 enregistrement d'Agadir visible (y compris accès indirect Odoo natif) | **P0** |
| **TS-03** | **Sécurité financière** | Connecter Gestionnaire Cheptel / Magasinier et inspecter vues/RPC `amanus.cost.entry` | Champs financiers masqués et accès modèle refusé | **P0/P1** |
| **TP-01** | **Performance** | Charger jeu de données profil Moyen (15 000 animaux, 50 000 pesées) et exécuter recherche + dashboard | Respect des seuils cibles `Q-11` (< 1,5 s fiche, < 5 s rapport) | **P1** |
| **TR-01** | **Non-régression & Activation** | Activer puis désactiver drapeau `Alimentation` dans `res.config.settings` | Menus masqués sans erreur ; historique `amanus.feed.distribution` intact en base | **P0** |
| **TC-01** | **Compatibilité C / E** | Exécuter la suite complète `TU-*`, `TI-*`, `TS-*` en CI sur **Odoo 19 Community** puis sur **Odoo 19 Enterprise** | 100 % des tests verts sur les deux éditions | **P0/P1** |
