# 02 — CHECKLIST DES CONFIGURATIONS ODOO 19 NECESSAIRES

Cette checklist détaille le paramétrage standard à appliquer **après installation des modules** de Catégories A et B sur l'environnement de référence Odoo 19 Community.

---

## A. Configuration générale

- [ ] **Langues** : Activer `Français (fr_FR)` (langue par défaut) et `Arabe (ar_001)` ; vérifier la bascule RTL côté utilisateur.
- [ ] **Devise** : Activer et définir le **Dirham marocain (`MAD`)** comme devise principale de la société.
- [ ] **Fuseau horaire** : Définir `Africa/Casablanca` sur les utilisateurs modèles et tâches planifiées.
- [ ] **Formats de date et nombres** : Vérifier `dd/MM/yyyy` (FR), séparateur décimal `,` et milliers ` ` (cohérent avec l'usage marocain).
- [ ] **Multi-company** : Configurer la société principale (ex. *Élevage Atlas SARL*) avec son ICE (15 chiffres via `l10n_ma`), RC, IF, Patente et logo. Laisser le partage des partenaires/articles selon la politique du groupe.
- [ ] **Utilisateurs et groupes** : Créer des modèles/groupes correspondant aux 13 profils du cahier des charges (§ 16.2) ; activer la politique de mots de passe forts.
- [ ] **Paramètres de sécurité** : Désactiver l'inscription publique (`auth_signup` en mode invitation uniquement), configurer les délais d'expiration de session et limiter la taille des pièces jointes si nécessaire.

---

## B. Configuration comptable Maroc (`account` + `l10n_ma`)

> **Avertissement réglementaire** : Ne pas inventer de taux ou de règles d'exonération fiscale. Tous les paramètres ci-dessous doivent être **validés par un expert-comptable marocain** lors du paramétrage client.

- [ ] **Plan comptable marocain (`l10n_ma`)** : Vérifier le chargement du Plan Comptable Général Marocain (classes 1 à 8) et des comptes par défaut (clients `3421`, fournisseurs `4411`, ventes, achats).
- [ ] **Journaux comptables** : Configurer les journaux Ventes (`VTE`), Achats (`ACH`), Banque (`BNQ`), Caisse (`CAI`) et Opérations Diverses (`OD`).
- [ ] **Taxes TVA** : Vérifier les taxes chargées par `l10n_ma` (taux standards et exonérations).
- [ ] **Tests spécifiques sur la TVA agricole** :
  - Vérifier avec l'expert-comptable le régime applicable aux **animaux vivants**, **aliments du bétail**, **médicaments vétérinaires** et **produits bruts (lait cru, œufs, laine, miel)** (exonération sans droit à déduction vs taux réduit/normal selon chiffre d'affaires et statut juridique de l'exploitation).
- [ ] **Positions fiscales** : Créer si nécessaire des positions fiscales (ex. *Client exonéré / Export*, *Fournisseur auto-entrepreneur*).
- [ ] **Comptes de charges et produits** : Configurer les comptes par défaut sur les catégories d'articles (*Animaux négoce*, *Aliments*, *Médicaments*, *Produits animaux*, *Prestations vétérinaires*).
- [ ] **Conditions de paiement** : Paramétrer *Comptant*, *30 jours*, *60 jours*, *Fin de mois*.
- [ ] **Paramètres de facturation** : Séquence légale marocaine des factures, mentions obligatoires (ICE client/société, IF, RC), politique de facturation sur quantités livrées/reçues.

---

## C. Configuration des stocks (`stock`, `stock_account`, `product_expiry`)

- [ ] **Entrepôts (`stock.warehouse`)** : Créer un entrepôt dédié par exploitation/ferme (ex. *Ferme Marrakech*, *Ferme Agadir*).
- [ ] **Emplacements internes (`stock.location`)** : Structurer sous chaque entrepôt les emplacements physiques (*Magasin Aliments*, *Armoire Vétérinaire*, *Chambre Froide / Stock Lait*, *Quai Réception/Expédition*).
- [ ] **Unités de mesure (`uom`)** : Activer les UoM multiples et vérifier les conversions (*kg*, *tonne*, *g*, *litre*, *sac 25 kg*, *sac 50 kg*, *unité / tête*).
- [ ] **Catégories de produits (`product.category`)** : Créer l'arborescence métier (*Animaux négoce*, *Aliments & Fourrages*, *Médicaments & Vaccins*, *Productions animales*, *Équipements & Consommables*).
- [ ] **Méthodes de valorisation *(en attente arbitrage `Q-09` — ne pas figer pour la production)*** :
  - *Options disponibles nativement dans Odoo 19 Community* :
    - **Méthode de coût (`property_cost_method`)** : Prix Standard (`standard`), Coût Moyen Pondéré / CUMP (`average`), ou Premier Entré Premier Sorti (`fifo`).
    - **Valorisation comptable (`property_valuation`)** : Manuelle / Périodique (`manual_periodic`) ou Automatisée / Temps réel (`real_time`).
  - *Paramétrage neutre proposé pour la base de développement (`amanus_dev_ref` uniquement)* : **Prix Standard / CUMP** avec **Valorisation Manuelle (`manual_periodic`)**, sans préjuger du choix définitif de production qui sera tranché avec `Q-09`.
- [ ] **Traçabilité lots & péremptions** : Activer le suivi par **Lots (`lot`)** dès P0 ; activer **Dates d'expiration (`use_expiration_date`)** en P1 (`product_expiry`) sur les médicaments et produits animaux périssables.
- [ ] **Règles de réapprovisionnement** : Configurer les seuils minimum (`stock.warehouse.orderpoint`) sur les aliments et médicaments critiques.

---

## D. Configuration achats et ventes (`purchase`, `sale_management`)

- [ ] **Séquences** : Personnaliser les préfixes par société/exercice (`DA/`, `BC/`, `BL/`, `FA/`).
- [ ] **Conditions de paiement & Listes de prix** : Configurer les listes de prix (`product.pricelist`) par typologie client (*Particulier*, *Grossiste*, *Coopérative*) en `MAD`.
- [ ] **Politique de facturation** :
  - Achats : *Sur quantités reçues* (contrôle 3 voies commande/réception/facture).
  - Ventes : *Sur quantités livrées* (indispensable pour la vente au poids réel pesé à l'expédition).
- [ ] **Réceptions et livraisons partielles** : Activer la gestion des reliquats (*Backorders*) sur les types d'opérations de l'entrepôt.

---

## E. Configuration des fonctions transversales

- [ ] **Chatter et activités** : Paramétrer les types d'activités (`mail.activity.type`) métier (*Contrôle réception*, *Rappel paiement*, *Maintenance*).
- [ ] **Pièces jointes & Journalisation** : Vérifier le stockage `filestore` sur disque (et non en base PostgreSQL) et le niveau de log Odoo (`--log-level=info` en prod, `debug` en dev).
- [ ] **Droits d'accès & Multi-company** : Tester l'isolation `company_id` entre deux sociétés fictives avant tout développement Amanus.
- [ ] **Paramètres de reporting** : Configurer `web.base.url` et tester l'impression QWeb PDF (`wkhtmltopdf`) avec caractères français et arabes.
