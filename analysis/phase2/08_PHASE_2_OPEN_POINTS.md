# 08 — POINTS OUVERTS, DÉCISIONS NON VALIDÉES ET RISQUES (FIN PHASE 2)

Ce document recense l'ensemble des points nécessitant une validation formelle d'Amanus, les vérifications techniques à exécuter sur Odoo 19.0 live et les risques résiduels avant le démarrage du développement (Phase 3).

---

## 1. Décisions architecturales recommandées en attente de validation (`DEC-02`, `DEC-04` à `DEC-09`)

| ID | Recommandation utilisée comme hypothèse en Phase 2 | Validation requise avant dev |
|---|---|---|
| **DEC-02** | Modèles dédiés `amanus.animal` / `amanus.herd.lot` séparés du stock matériel `stock`. | Validation architecturale Amanus |
| **DEC-04** | Découpage en 11 modules principaux + 9 micro-modules ponts (`auto_install: True`). | Validation architecturale Amanus |
| **DEC-05** | Retrait de `l10n_ma` du `depends` de `amanus_livestock_core` (installé au niveau déploiement Maroc / Finance). | Validation architecturale Amanus |
| **DEC-06** | Désactivation fonctionnelle par drapeaux `res.config.settings` (préservation historique). | Validation architecturale Amanus |
| **DEC-07** | Architecture financière à 3 couches et règles anti-double comptabilisation. | Validation Amanus + Expert-comptable |
| **DEC-08** | Extension optionnelle MRP (`amanus_livestock_feeding_mrp`) réservée en P2. | Validation Amanus |
| **DEC-09** | Traçabilité multi-lots via `stock.move` / `stock.move.line` (et non `Many2one lot_id` unique). | Validation technique Amanus |

---

## 2. Points à arbitrer sur incohérences P0 / P1 identifiées en Phase 2

1. **Isolation de `product_expiry` et `stock_landed_costs` hors du socle P0** :
   - *Point* : Ces deux modules Odoo sont classés P1, mais figuraient initialement dans les `depends` de `feeding`/`health`/`purchase` (P0).
   - *Recommandation* : Valider la création des 2 ponts P1 (`amanus_livestock_stock_expiry` et `amanus_livestock_purchase_landed`) pour garder le socle P0 minimal. *(Non bloquant si tranché avant création des `__manifest__.py`.)*
   - *Rôle valideur* : Architecte / Direction Amanus.
2. **Paramétrage fiscal marocain (`l10n_ma` — TVA agricole)** :
   - *Point* : Les régimes d'exonération/taux TVA sur animaux vivants, aliments, médicaments et produits bruts ne doivent pas être devinés.
   - *Rôle valideur* : Expert-comptable marocain mandaté par Amanus.
3. **Choix client sur `Q-09` (Valorisation des stocks)** :
   - *Point* : Confirmer le paramétrage par défaut du gabarit client (ex. CUMP + valorisation manuelle/périodique) tout en gardant le choix configurable par client.
   - *Rôle valideur* : Comptable / Amanus.

---

## 3. Tests techniques à exécuter sur instance Odoo 19.0 live

1. **Rendu Arabe RTL des rapports PDF QWeb (`wkhtmltopdf`)** et de `spreadsheet_dashboard` sous Linux (polices arabes, alignement colonnes/montants).
2. **Vérification des écritures `l10n_ma`** sur factures d'achat/vente agricoles en Odoo 19.0.
3. **Validation croisée en CI sur Odoo 19 Enterprise** (non exécutable sans environnement Enterprise disponible).

---

## 4. Risques résiduels majeurs

| Risque | Gravité | Mitigation prévue en Phase 2 / 3 |
|---|---|---|
| **Performance sur profil Grand groupe (`Q-11`, > 15 000–100 000 animaux)** | Élevée | Index SQL définis en D2.2, vues SQL d'agrégation en D2.5, tests de charge `TP-01` obligatoires. |
| **Complexité des `ir.rule` multi-exploitations sur modèles natifs Odoo** | Élevée | Tests de sécurité systématiques `TS-02` sur `stock.picking`, `purchase.order`, `sale.order`. |
| **Contournement ou oubli de motif sur dérogations sanitaires (`Q-07`)** | Moyenne | Contrainte serveur + journalisation immuable dans `amanus.audit.log`. |
