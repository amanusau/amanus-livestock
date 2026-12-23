# 05 — REVUE DU MODÈLE FINANCIER ET ANTI-DOUBLE COMPTABILISATION

Ce document formalise l'architecture financière d'Amanus Livestock en trois couches distinctes afin de garantir la cohérence comptable, la précision du coût de revient par animal/lot et **l'absence totale de double comptabilisation**.

---

## 1. Architecture financière en 3 couches

| Couche | Modules Odoo / Amanus | Rôle et périmètre | Priorité |
|---|---|---|---|
| **Couche 1 : Comptabilité générale** | `account`, `l10n_ma` (Odoo Community) | Enregistrement légal des factures clients/fournisseurs, avoirs, règlements, taxes TVA, journaux, créances et dettes. | **P0** |
| **Couche 2 : Comptabilité analytique** | `analytic` (Odoo Community multi-plans) | Ventilation des charges et revenus par axes : *Exploitation*, *Espèce*, *Activité*, *Lot / Campagne*. | **P1** |
| **Couche 3 : Moteur de coût de revient** | `amanus_livestock_finance` (Amanus) | Calcul du coût de revient unitaire (animal, lot, litre de lait, kg de viande), répartition des charges indirectes, budgets (`amanus.budget`) et rentabilité. | **P1 / P2** |

---

## 2. Source de vérité et règle d'or anti-double comptabilisation

**Principe fondamental** : Une dépense ne doit être comptabilisée **qu'une seule fois** dans le coût de revient, soit à l'achat (si consommation directe), soit à la sortie de stock (si article stocké).

### Règles de flux par nature de charge

1. **Achats d'aliments et de médicaments (articles stockés)** :
   - *À la facture fournisseur (`account.move`)* : enregistrement en comptabilité générale (achat / dette fournisseur). **Ne pas imputer directement au coût de revient d'un animal/lot à ce stade** (car l'aliment est encore en stock).
   - *À la distribution alimentaire / traitement validé* : la sortie de stock valorisée (prix d'achat historique / CUMP au moment de la sortie, majoré des frais annexes `stock_landed_costs`) génère une ligne de coût analytique Amanus imputée sur `lot_line_id` ou `animal_id`.
   - *Pertes de stock* : imputées en charge analytique sur l'exploitation (et non sur un animal particulier).
2. **Achats d'animaux & Frais annexes d'achat** :
   - *À la réception validée + facture* : le prix d'achat HT + frais annexes affectés (transport, commission, assurance) constituent le **coût d'acquisition initial** de l'animal ou de la ligne de lot (`amanus.herd.lot.line`).
3. **Prestations externes directes (ex. honoraires vétérinaires, transport vente)** :
   - *À la facture fournisseur* : ventilation directe sur les plans analytiques Odoo (`Exploitation`, `Lot` ou `Animal`) si rattachée à un objet précis.
4. **Charges indirectes d'exploitation (eau, électricité, personnel partagé, maintenance)** :
   - Enregistrées en comptabilité générale et analytique au niveau de l'**Exploitation**.
   - En fin de période (ou à la demande), le moteur de répartition Amanus ventile ces charges indirectes vers les lots/animaux actifs selon la clé configurée (effectif moyen, poids, consommation, surface, manuel), en traçant l'écriture analytique de contrepartie pour éviter toute double prise en compte.

---

## 3. Flux lors de l'individualisation progressive et des ventes partielles

### Cas A — Individualisation progressive (`N` animaux extraits d'un lot de `M`)
- Soit un lot collectif (`lot_line_id`) ayant accumulé un coût total $C_{\text{lot}}$ pour $M$ animaux (achat + alimentation + santé).
- Lorsqu'on individualise $N$ animaux ($N \le M$) :
  - Chaque animal créé hérite d'une quote-part $c_{\text{unit}} = \frac{C_{\text{lot}}}{M}$ (au prorata des têtes par défaut, ou du poids si arbitré par Amanus).
  - Le coût résiduel du lot collectif devient $C_{\text{lot}}' = C_{\text{lot}} - N \times c_{\text{unit}}$.
  - **Invariance garantie** : $C_{\text{lot}}' + \sum_{i=1}^{N} c_i = C_{\text{lot}}$. Aucun euro/dirham n'est créé ni dupliqué.

### Cas B — Vente partielle d'un lot collectif (`K` animaux vendus sur `M`)
- À la validation de la livraison :
  - Une quote-part $K \times \frac{C_{\text{lot}}}{M}$ est basculée en **Coût des animaux vendus (COGS analytique)** pour le calcul de marge sur la vente.
  - Le coût restant porté par le lot actif est réduit d'autant : $C_{\text{lot}}' = C_{\text{lot}} \times \frac{M - K}{M}$.
  - Le chiffre d'affaires de la facture client est rapproché du COGS analytique des $K$ animaux vendus, tandis que les $M - K$ animaux restants conservent exactement leur coût accumulé réel.

### Cas C — Mortalité d'un animal ou de `D` animaux d'un lot
- Le coût accumulé sur l'animal décédé (ou la quote-part du lot) est figé en **perte sur mortalité** dans l'analyse de rentabilité du lot/exploitation (il n'est pas réaffecté artificiellement aux survivants, sauf règle de gestion contraire explicitement choisie).
