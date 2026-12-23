# 09 — LISTE CONSOLIDÉE DES QUESTIONS OUVERTES ET ARBITRAGES

Ce document regroupe les décisions métier et techniques à trancher par **Amanus**, classées par niveau de criticité avant le lancement de la conception technique détaillée (Phase 2).

---

## 1. Décisions bloquantes (à trancher avant Phase 2)

| ID | Thème | Question / Arbitrage attendu | Options possibles | Impact si non tranché |
|---|---|---|---|---|
| **Q-01** | **Lots mixtes vs 1 lot = 1 espèce** | Le CDC (§ 3.3) autorise les lots multi-espèces avec suivi séparé. Souhaitez-vous maintenir cette complexité (`amanus.herd.lot.line`) ou adopter la règle « 1 lot = 1 espèce » (plusieurs lots dans un même enclos) ? | A) Lots mixtes (`lot.line`, défaut CDC) <br/>B) 1 lot = 1 espèce | Structure de données cœur de `amanus_livestock_herd`, pesées, rations et coûts. |
| **Q-02** | **Topologie de déploiement** | Quel modèle d'hébergement est retenu pour les clients ? | A) 1 base PostgreSQL par client <br/>B) Base mutualisée multi-sociétés (`res.company`) | Règles `ir.rule`, isolation partenaires/articles, scripts de backup/restauration. |
| **Q-03** | **Comptabilité générale (`FI004`)** | Le module `account` + `l10n_ma` d'Odoo 19 Community (facturation, journaux, écritures de base) suffit-il pour les clients cibles, ou certains exigeront-ils Odoo Enterprise (`account_accountant`) pour le rapprochement bancaire automatisé et les états financiers ? | A) Community `account` + `l10n_ma` <br/>B) Cible mixte C/E selon client | Conception des flux financiers et budgétisation licence client. |
| **Q-04** | **Valorisation comptable du cheptel** | Les naissances, gains de poids et mortalités doivent-ils rester purement analytiques/extra-comptables (coût de revient), ou générer des écritures comptables automatiques d'actif biologique en comptabilité générale ? | A) Analytique uniquement (recommandé V1) <br/>B) Écritures comptables automatiques | Plan comptable `l10n_ma`, validation expert-comptable marocain. |
| **Q-05** | **Vente au poids (`VE007`)** | Confirmez-vous la priorité **P0** pour la vente au poids réel pesé à l'expédition (absente du tableau 14.9 mais présente en 18.10) ? | A) Maintenir en P0 <br/>B) Décaler en P1 | Périmètre V1.0 de `amanus_livestock_sale`. |

---

## 2. Décisions structurantes (à trancher pendant la Phase 2)

| ID | Thème | Question / Arbitrage attendu | Impact |
|---|---|---|---|
| **Q-06** | **Prorata d'individualisation** | Lors de l'individualisation partielle d'un lot, répartir les coûts accumulés au prorata du **nombre de têtes** ou du **poids** ? | Algorithme de transfert de coût (`amanus_livestock_finance`). |
| **Q-07** | **Blocages sanitaires (`VE011`)** | Un animal en quarantaine ou en délai d'attente doit-il être **strictement bloqué** à la vente/livraison, ou **dérogatoire** avec approbation Direction/Vétérinaire ? | Workflow `amanus_livestock_sale_health` (P1). |
| **Q-08** | **Clés de répartition indirecte** | Quelles clés de répartition des charges indirectes sont prioritaires en P1 (effectif, poids, consommation, surface, manuel %) et à quelle fréquence ? | Moteur analytique (`amanus_livestock_finance`). |
| **Q-09** | **Valorisation des stocks (`stock_account`)** | Quel mode de valorisation comptable sur les catégories Aliments/Médicaments/Produits : **manuelle/périodique** ou **automatisée temps réel** (CUMP / FIFO) ? | Paramétrage `product.category`. |
| **Q-10** | **Interface Arabe RTL (`AD005`)** | Confirmez-vous que l'interface Arabe + RTL complet est bien livrée en **V1.1 (P1)** (CDC § 14.13) et le Français en **V1.0 (P0)** ? | Planning V1.0 vs V1.1. |
| **Q-11** | **Volumétrie cible** | Quel est le volume maximal attendu par base (nombre d'animaux actifs, fermes, utilisateurs simultanés) pour calibrer les tests de charge ? | Dimensionnement VPS/PostgreSQL et indexation. |
