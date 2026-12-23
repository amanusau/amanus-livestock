# 01 — MODULES STANDARDS ODOO 19.0 À INSTALLER

Ce document recense les modules standards **Odoo 19.0 Community** (`LGPL-3`, vérifiés sur `odoo/odoo` branche `19.0`) constituant le socle applicatif d'**Amanus Livestock**. Aucune application Odoo superflue (CRM, Site web, eCommerce, Point de vente, etc.) ne doit être installée par défaut.

> **Important (séparation P0 / P1)** : Ne pas installer automatiquement tous les modules des catégories A et B dès le socle initial. Seuls les modules **P0** doivent être installés pour V1.0 ; les modules **P1** (`product_expiry`, `stock_landed_costs`, `hr`, `project`, `maintenance`, `calendar`) sont installés lors de la préparation de V1.1. Voir la matrice détaillée dans [07_P0_P1_INSTALLATION_MATRIX.md](file:///c:/Users/Amanus/Documents/GitHub/amanus-livestock/analysis/environment/07_P0_P1_INSTALLATION_MATRIX.md).

---

## Catégorie A — Modules obligatoires (Socle)

| Nom technique | Fonction métier | Dépendances natives (19.0) | Utilité pour Amanus Livestock | Priorité | Édition | Statut | Risques de dépendances indirectes |
|---|---|---|---|---|---|---|---|
| `base` | Cœur framework, sociétés, utilisateurs, droits (`ir.rule`), langues | `[]` | Socle technique, multi-company (`res.company`), sécurité | P0 | Community | Obligatoire | Aucun (racine) |
| `web` | Interface web OWL, vues, rapports QWeb, gestion RTL | `['base']` | Interface utilisateur, support RTL arabe | P0 | Community | Obligatoire | Aucun |
| `mail` | Discuss, Chatter (`mail.thread`), activités (`mail.activity`), pièces jointes | `['base', 'base_setup', 'bus', 'web_tour', 'html_editor']` | Traçabilité champs (`tracking=True`), alertes, documents | P0 | Community | Obligatoire | Aucun risque bloquant |
| `contacts` | Annuaire centralisé partenaires | `['base', 'mail']` | Fournisseurs, clients, vétérinaires, transporteurs | P0 | Community | Obligatoire | Aucun |
| `product` | Catalogue articles, variantes, listes de prix, unités de mesure (`uom`) | `['base', 'mail', 'uom']` | Aliments, médicaments, produits animaux, articles négoce animal | P0 | Community | Obligatoire | Tire `uom` (nécessaire pour kg/tonne/litre/tête) |
| `stock` | Entrepôts, emplacements, mouvements, lots/séries, inventaires | `['product', 'barcodes_gs1_nomenclature', 'digest']` | Stocks aliments, médicaments, produits finis, entrepôts par ferme | P0 | Community | Obligatoire | Tire `barcodes_gs1_nomenclature` et `digest` |
| `account` | Invoicing : factures clients/fournisseurs, avoirs, paiements, journaux, taxes | `['base_setup', 'onboarding', 'product', 'analytic', 'portal', 'digest']` | Facturation et comptabilité générale de base (`DEC-11`) | P0 | Community | Obligatoire | Tire `analytic` et `portal` automatiquement |
| `l10n_ma` | Plan comptable marocain, TVA Maroc, champ ICE | `['base', 'account']` | Localisation comptable et fiscale Maroc (`DEC-11`) | P0 | Community | Obligatoire (déploiement Maroc) | Tire `account` (déjà installé) ; ne pas mettre dans `depends` de `amanus_livestock_core` |
| `purchase` | Commandes fournisseurs, RFQ, contrôle factures | `['account']` | Socle achats (animaux, aliments, médicaments, matériel) | P0 | Community | Obligatoire | Tire `account` |
| `sale_management` *(inclut `sale`)* | Devis, commandes clients, facturation commerciale | `['sale', 'digest']` (`sale`: `['sales_team', 'account_payment', 'utm']`) | Socle ventes (animaux individuels, lots, produits) | P0 | Community | Obligatoire | Tire `sales_team`, `account_payment` (`payment`, `portal`), `utm` |

---

## Catégorie B — Modules fonctionnels nécessaires

| Nom technique | Fonction métier | Dépendances natives (19.0) | Utilité pour Amanus Livestock | Priorité | Édition | Statut | Risques de dépendances indirectes |
|---|---|---|---|---|---|---|---|
| `stock_account` | Valorisation comptable des stocks | `['stock', 'account']` | Valorisation aliments, médicaments et produits finis | P0 | Community | Obligatoire (via `purchase_stock`/`sale_stock`) | Configurer prudemment `product.category` (périodique vs temps réel) |
| `purchase_stock` | Réceptions stock liées aux commandes d'achat | `['stock_account', 'purchase']` | Réceptions partielles/complètes, entrée aliments/médicaments/animaux | P0 | Community | Obligatoire (V1.0) | Tire `stock_account` |
| `sale_stock` | Livraisons stock liées aux commandes de vente | `['sale', 'stock_account']` | Livraisons partielles/complètes, sortie produits/animaux | P0 | Community | Obligatoire (V1.0) | Tire `stock_account` |
| `analytic` | Comptabilité analytique multi-plans | `['base', 'mail', 'uom']` | Axes Exploitation, Espèce, Activité, Lot (`DEC-11`) | P0/P1 | Community | Obligatoire (tiré par `account`) | Aucun |
| `product_expiry` | Dates d'expiration, alerte et retrait sur `stock.lot` | `['stock']` | Péremption médicaments (`SA006`), aliments (`AL001`), produits (`PR010`) | P1 | Community | Nécessaire V1.1 | Activer uniquement sur catégories concernées |
| `stock_landed_costs` | Répartition des frais annexes sur coûts de stock | `['stock_account', 'purchase_stock']` | Transport, manutention, assurance sur achats (`AC010`) | P1 | Community | Nécessaire V1.1 | Tire `stock_account` et `purchase_stock` |
| `spreadsheet` & `spreadsheet_dashboard` | Tableaux de bord interactifs OWL | `spreadsheet`: `['bus', 'web', 'portal']` ; `dashboard`: `['spreadsheet']` | Tableaux de bord Direction et profils (`RP001`–`RP002`) | P0/P1 | Community | Nécessaire V1.0/V1.1 | Vérifier rendu RTL en arabe |
| `hr` | Annuaire employés, postes, départements | `['base_setup', 'digest', 'phone_validation', 'resource_mail', 'web']` | Personnel par exploitation (`OP004`, distinct de `res.users`) | P1 | Community | Nécessaire V1.1 (`operations`) | Tire `phone_validation` et `resource_mail` |
| `project` | Projets, tâches, récurrences | `['analytic', 'base_setup', 'mail', 'portal', 'rating', 'resource', 'web', 'web_tour', 'digest']` | Tâches quotidiennes et récurrentes des fermes (`OP005`–`OP006`) | P1 | Community | Nécessaire V1.1 (`operations`) | Tire `resource` et `rating` |
| `maintenance` | Équipements, maintenance préventive/corrective | `['mail']` | Tracteurs, matériel traite, pompes (`OP007`–`OP008`) | P1/P2 | Community | Nécessaire V1.1 (`operations`) | Léger, aucun risque |

---

## Catégorie C — Modules optionnels (activables selon besoin client)

| Nom technique | Fonction métier | Dépendances natives (19.0) | Utilité pour Amanus Livestock | Priorité | Édition | Statut | Risques |
|---|---|---|---|---|---|---|---|
| `calendar` | Calendrier et réunions | `['base', 'mail']` | Vue calendrier des interventions vétérinaires / tâches | P1 | Community | Optionnel | Aucun |
| `purchase_requisition` | Commandes cadres fournisseurs (Blanket Orders) | `['purchase']` | Contrats d'approvisionnement annuel aliments/fourrages | P1/P2 | Community | Optionnel | Ne remplace pas `amanus.purchase.request` |
| `hr_holidays` | Gestion des congés | `['hr', 'calendar', 'resource']` | Suivi absences du personnel terrain (si demandé) | P2 | Community | Optionnel | Non inclus V1 par défaut |
| `stock_dropshipping` | Livraison directe fournisseur → client | `['sale_stock', 'purchase_stock']` | Négoce direct d'animaux sans passage ferme (si pertinent) | P2 | Community | Optionnel | Complexifie les routes stock |

---

## Catégorie D — Modules réservés aux extensions futures (P2)

| Nom technique | Fonction métier | Dépendances natives (19.0) | Utilité pour Amanus Livestock | Priorité | Édition | Statut | Risques |
|---|---|---|---|---|---|---|---|
| `mrp` | Nomenclatures (`mrp.bom`) et ordres de fabrication (`mrp.production`) | `['product', 'stock', 'resource']` | Fabrication d'aliments composés à la ferme (`amanus_livestock_feeding_mrp`) | P2 | Community | Réservé P2 | Ne pas installer en V1 sauf client pilote |
| `mrp_account` | Valorisation et coût de revient des OF | `['mrp', 'stock_account']` | Coût réel de l'aliment composé fabriqué | P2 | Community | Réservé P2 | Dépend de `mrp` et `stock_account` |

---

## Modules Enterprise explicitement exclus du socle
Les modules suivants ne doivent **jamais** être requis par Amanus Livestock : `account_accountant`, `account_reports`, `account_budget`, `quality_control`, `approvals`, `planning`, `documents`, `stock_barcode`, `mrp_workorder`, `mrp_plm`.
