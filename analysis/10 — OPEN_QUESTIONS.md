# 10 — QUESTIONS OUVERTES ET ARBITRAGES ATTENDUS D'AMANUS

Avant de lancer la conception détaillée (Phase 2) et le développement, les décisions suivantes doivent être arbitrées par **Amanus**.

---

## 1. Arbitrages d'architecture et d'édition Odoo

1. **Comptabilité générale en Community vs Enterprise (`FI004`)** :
   - Odoo 19 Community inclut la facturation, les écritures comptables, les journaux et la localisation marocaine (`l10n_ma`), mais **n'inclut pas** le rapprochement bancaire automatisé, l'OCR des factures ni les états financiers légaux dynamiques (`account_accountant`, Enterprise).
   - *Question* : Les clients cibles d'Amanus Livestock utilisent-ils un cabinet comptable externe (auquel cas Community suffit largement) ou exigent-ils une tenue comptable complète et un rapprochement bancaire avancé directement dans Odoo ?
2. **Modèle de déploiement cible** :
   - Prévoit-on une instance **multi-bases** (1 base PostgreSQL dédiée par client) ou une instance **SaaS multi-entreprises partagée** (plusieurs clients dans une même base `res.company`) ? *(Le modèle 1 base par client simplifie la sauvegarde/restauration, les mises à jour et l'isolation stricte).*

---

## 2. Règles métier structurantes (Cheptel, Achats, Ventes, Santé)

3. **Traitement des lots multi-espèces** :
   - La section 3.3 autorise un lot collectif contenant plusieurs espèces (ex. 60 ovins + 20 caprins) tout en exigeant un suivi zootechnique et sanitaire séparé par espèce.
   - *Question* : Est-il réellement indispensable sur le terrain de mélanger plusieurs espèces dans une même référence de lot, ou peut-on imposer la règle plus simple « 1 lot = 1 espèce » (en autorisant plusieurs lots d'espèces différentes dans le même enclos) ? *(Une règle « 1 lot = 1 espèce » simplifierait considérablement les écrans, les pesées et les rations).*
4. **Vente au poids réel (`VE007`)** :
   - Lors d'une vente au kg, le prix définitif est-il saisi sur le bon de livraison après pesée à l'embarquement (et répercuté automatiquement sur la facture), ou estimé dès la commande puis ajusté ?
5. **Blocages sanitaires (`VE011`, `SA005`, `SA007`)** :
   - En cas de quarantaine ou de délai d'attente actif, le blocage de vente/livraison doit-il être **strictement bloquant** (impossible à contourner) ou **dérogatoire** (autorisable par un profil Direction/Vétérinaire avec motif obligatoire dans le journal d'audit) ?
6. **Individualisation progressive (`CH003`)** :
   - Lorsqu'on individualise 30 ovins d'un lot de 100, comment répartir les coûts accumulés du lot ? Au **prorata du nombre de têtes** (30/100) ou au **prorata du poids** si disponible ?

---

## 3. Finance, Coûts et Comptabilité

7. **Valorisation comptable du cheptel** :
   - Les naissances, gains de poids et mortalités doivent-ils générer uniquement des mouvements analytiques/extra-comptables (coût de revient et rentabilité de gestion), ou doivent-ils aussi générer des écritures comptables de variation de stock / actif biologique en comptabilité générale ?
8. **Clés de répartition des charges indirectes (`FI008`)** :
   - Quelles clés prioritaires doivent être livrées en V1 (effectif moyen, poids vif, consommation alimentaire, surface/capacité, clé manuelle %) et à quelle fréquence (mensuelle, par clôture de campagne) ?

---

## 4. Priorisation V1, Langues et Ergonomie

9. **Périmètre exact de la mise en production initiale (V1 P0 vs V1.1 P1)** :
   - Confirmez-vous le lancement en deux paliers rapprochés : **V1.0 (P0)** centrée sur Cheptel + Achats/Ventes + Alimentation/Santé de base + Administration, suivie de **V1.1 (P1)** avec Reproduction, Production laitière/qualité, Coûts analytiques fins et Arabe RTL complet ?
10. **Interface Arabe RTL (`AD005`)** :
    - L'interface Arabe RTL et les documents PDF en arabe sont-ils exigés dès la V1.0 pour les utilisateurs terrain, ou confirmés en **P1** comme indiqué dans le tableau 14.13 du cahier des charges ?
11. **Volumétrie cible pour les tests de performance** :
    - Quel est le volume maximal attendu par base client (nombre d'animaux actifs, nombre d'exploitations, nombre d'utilisateurs simultanés) afin de dimensionner l'infrastructure et les objectifs de temps de réponse ?
