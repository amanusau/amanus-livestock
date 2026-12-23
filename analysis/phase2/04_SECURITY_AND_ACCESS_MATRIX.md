# D2.4 — MATRICE DES DROITS, SÉCURITÉ ET ISOLATION MULTI-NIVEAUX

Ce document définit les **13 profils utilisateurs** du cahier des charges (§ 16.2), la structure des groupes `res.groups`, les droits `ir.model.access.csv` et les règles d'enregistrement `ir.rule` garantissant l'isolation stricte entre clients, sociétés et exploitations.

---

## 1. Architecture de sécurité à 3 niveaux

1. **Isolation client (`Q-02`, `DEC-10`)** : 1 base PostgreSQL dédiée par client (`dbfilter`, `list_db = False`).
2. **Isolation multi-sociétés (`company_id`)** : règles natives Odoo `['|', ('company_id', '=', False), ('company_id', 'in', company_ids)]` sur tous les modèles Amanus et Odoo.
3. **Isolation multi-exploitations (`farm_id` / `allowed_farm_ids`)** :
   - Champ `allowed_farm_ids` (`Many2many('amanus.farm')`) sur `res.users`.
   - Groupe transversal `group_amanus_all_farms` (Direction générale / Administrateur) contournant la restriction par ferme.
   - Règle `ir.rule` sur tous les modèles Amanus porteurs de `farm_id` : `[('farm_id', 'in', user.allowed_farm_ids.ids)]`.

---

## 2. Matrice des 13 profils utilisateurs

**Légende** : `L` Lecture · `C` Création · `M` Modification · `S` Suppression · `V` Validation · `A` Approbation · `X` Annulation · `R` Rapports · `F` Données financières · `Fermes` Périmètre d'accès (`Toutes` vs `Assignées`)

| # | Profil (`res.groups`) | Cheptel | Alim. | Santé | Repro. | Prod. | Achats | Ventes | Opérations | Rapports (`R`) | Finance (`F`) | Fermes |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | **Administrateur** | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | L,C,M,S,V,A,X | Tous | Oui | Toutes |
| 2 | **Direction générale** | L,A,X | L,A,X | L,A,X | L | L | L,A,X | L,A,X | L | Tous consolidés | Oui | Toutes |
| 3 | **Resp. d'exploitation** | L,C,M,V | L,C,M,V | L,C,M | L,C,M | L,C,M | L,C (demandes) | L | L,C,M,V | Exploitation | Coûts ferme | Assignées |
| 4 | **Gestionnaire cheptel** | L,C,M,V | L | L | L | L | — | — | L | Cheptel | Non | Assignées |
| 5 | **Resp. alimentation** | L | L,C,M,V | L | L | — | L | — | L | Alimentation | Coûts alim. | Assignées |
| 6 | **Resp. sanitaire / Vétérinaire** | L | L | L,C,M,V,A | L | L | L | L (dérog. Q-07) | L | Santé | Coûts santé | Assignées |
| 7 | **Resp. reproduction** | L,C,M | L | L | L,C,M,V | — | — | — | L | Reproduction | Non | Assignées |
| 8 | **Resp. production** | L | L | L | L | L,C,M,V | — | L | L | Production | Non | Assignées |
| 9 | **Magasinier** | L | L,C,M (stock) | L,C,M (stock) | — | L | L,V (réceptions) | L,V (livraisons) | L | Stocks | Non | Assignées |
| 10 | **Resp. achats** | L | L | L | — | — | L,C,M,V | — | L | Achats | Prix achats | Assignées / Toutes |
| 11 | **Resp. commercial** | L | — | L (alertes) | — | L | — | L,C,M,V | L | Ventes | Prix ventes | Assignées / Toutes |
| 12 | **Comptable / Resp. financier** | L | L | L | L | L | L,V (factures) | L,V (factures) | L | Financiers | Oui (total) | Toutes |
| 13 | **Technicien / Employé** | L (tâches) | L,C (saisie) | L,C (saisie) | L,C (saisie) | L,C (saisie) | — | — | L,C (tâches) | Limité | Non | Assignées |

*(Suppression `S` interdite sur tous les enregistrements validés métier pour les profils 2 à 13 ; réservée à l'Administrateur uniquement sur brouillons non liés.)*

---

## 3. Risques d'accès indirect via les modèles natifs Odoo & Mitigations

| Risque identifié | Vecteur d'accès indirect | Mitigation technique obligatoire (`ir.rule`) |
|---|---|---|
| **Consultation des stocks d'une autre ferme** | `stock.quant`, `stock.picking`, `stock.move` | Ajouter `farm_id` (related depuis `warehouse_id` ou explicite) et appliquer `ir.rule` `[('farm_id', 'in', user.allowed_farm_ids.ids)]` hors `group_amanus_all_farms`. |
| **Consultation des achats/ventes d'une autre ferme** | `purchase.order`, `sale.order` | Ajouter `farm_id` obligatoire sur `purchase.order`/`sale.order` + `ir.rule` par `allowed_farm_ids`. |
| **Fuite de coûts financiers vers profils terrain** | `account.move`, `account.analytic.line`, `amanus.cost.entry` | Restreindre `amanus.cost.entry` et `account.move` aux groupes Finance/Direction/Achats/Commercial selon périmètre ; masquer les champs monétaires (`groups="amanus_livestock_core.group_amanus_finance_read"`) dans les vues Cheptel/Santé/Alim. |
| **Pièces jointes orphelines (`ir.attachment`)** | Accès direct aux fichiers joints | `ir.attachment` hérite nativement des droits `read` du modèle parent (`res_model`, `res_id`). Toujours renseigner `res_model`/`res_id` et ne jamais stocker de justificatifs sans objet rattaché. |
