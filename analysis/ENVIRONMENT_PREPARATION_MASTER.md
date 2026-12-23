# SYNTHÈSE — PRÉPARATION DE L'ENVIRONNEMENT ODOO 19 POUR AMANUS LIVESTOCK

Ce document synthétise le plan complet d'installation, de configuration et de gouvernance de l'environnement **Odoo 19.0 Community** qui servira de fondation au développement d'**Amanus Livestock**.

---

## 1. Dossiers livrés dans `analysis/environment/`

1. [01_ODOO_19_STANDARD_MODULES.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/01_ODOO_19_STANDARD_MODULES.md) — Liste vérifiée (branche `19.0`, `LGPL-3`) des modules Catégories A (Socle), B (Fonctionnels), C (Optionnels) et D (`mrp`/`mrp_account` réservés P2).
2. [02_ODOO_CONFIGURATION_CHECKLIST.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/02_ODOO_CONFIGURATION_CHECKLIST.md) — Checklist de paramétrage (Général, Comptabilité Maroc `l10n_ma`, Stocks, Achats/Ventes, Fonctions transversales).
3. [03_TECHNICAL_ENVIRONMENT_ARCHITECTURE.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/03_TECHNICAL_ENVIRONMENT_ARCHITECTURE.md) — Architecture technique Linux / Docker Compose, Nginx SSL, Git, workers et dimensionnement.
4. [04_DATABASE_AND_DEPLOYMENT_STRATEGY.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/04_DATABASE_AND_DEPLOYMENT_STRATEGY.md) — Stratégie 1 base PostgreSQL dédiée par client (`DEC-10`), bases Dev/Test/Démo/Prod et sauvegardes.
5. [05_INSTALLATION_PROCEDURE.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/05_INSTALLATION_PROCEDURE.md) — Procédure reproductible en 12 étapes (prérequis et résultats attendus).
6. [06_ENVIRONMENT_READINESS_CHECKLIST.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/06_ENVIRONMENT_READINESS_CHECKLIST.md) — Checklist finale de validation Go/No-Go environnement.

---

## 2. Préparation immédiate vs Attente serveur

- **Dès maintenant (sans serveur)** : montage d'un environnement local **Docker Compose** (Odoo 19.0 Community + PostgreSQL 16) sur poste développeur, installation des modules Catégories A & B, tests `l10n_ma` et PDF Arabe RTL, structuration des branches Git (`main`, `staging`, `develop`) et scripts de backup.
- **À l'acquisition du serveur (Staging / Production)** : provisionnement VPS Ubuntu 24.04 LTS, configuration DNS/Nginx/Let's Encrypt, stockage externe des sauvegardes, supervision et tests de charge.

---

## 3. Points restant soumis à arbitrage ou validation externe

1. **Validation fiscale Maroc (`l10n_ma`)** : confirmation par un expert-comptable marocain des régimes de TVA agricole (animaux vivants, aliments, médicaments, produits bruts) avant gel du paramétrage comptable type.
2. **RPO / RTO cibles** : validation par Amanus de la perte de données maximale acceptable (RPO, ex. 24h via backup quotidien vs 1h) et du délai de reprise (RTO) pour calibrer l'infrastructure de production.
3. **Arbitrages Phase 2 restants** : `Q-06` à `Q-11` (notamment `Q-09` sur le mode de valorisation des stocks `stock_account` et `Q-11` sur la volumétrie cible pour dimensionner les workers et la RAM serveur).
