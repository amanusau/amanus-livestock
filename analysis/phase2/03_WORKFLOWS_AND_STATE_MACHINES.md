# D2.3 — WORKFLOWS ET MACHINES À ÉTATS

Ce document spécifie les états, transitions, conditions de passage et profils autorisés pour l'ensemble des processus clés d'**Amanus Livestock**.

---

## 1. Animal (`amanus.animal.state`)

```mermaid
stateDiagram-v2
    [*] --> planned : Commande achat / Prévision
    [*] --> in_stock : Naissance / Réception / Individualisation
    planned --> in_stock : Réception validée
    in_stock --> quarantine : Mise en quarantaine (P1)
    quarantine --> in_stock : Sortie validée (Vétérinaire/Direction)
    in_stock --> sold : Livraison vente validée
    in_stock --> transferred : Transfert inter-ferme/société
    in_stock --> deceased : Mortalité déclarée
    quarantine --> deceased : Mortalité en quarantaine
    in_stock --> culled : Réforme validée
    in_stock --> missing : Disparition déclarée
    missing --> in_stock : Retrouvé (correction tracée)
```

- **Règle** : Les états terminaux (`sold`, `deceased`, `culled`) sont irréversibles sans opération de correction tracée dans `amanus.audit.log` réservée à l'Administrateur/Direction.

---

## 2. Lot collectif & Individualisation (`amanus.herd.lot`)

```mermaid
stateDiagram-v2
    [*] --> draft : Création lot
    draft --> active : Validation entrée / constitution
    active --> active : Individualisation partielle / Vente partielle / Mortalité
    active --> closed : current_qty totale = 0
```

- **Individualisation progressive** : `draft` → sélection `lot_line_id` + quantité $N \le \text{current\_qty}$ → création $N$ `amanus.animal` (`in_stock`) + décrémentation $\text{current\_qty} -= N$ + transfert hybride de coûts (`Q-06`) + création `amanus.animal.move` (`individualization`).
- **Entrée et sortie de cheptel** :
  - *Entrée* : `purchase` (uniquement sur `stock.picking` `done`), `birth` (`amanus.birth` validée), `temp_return`.
  - *Sortie* : `sale` (sur `stock.picking` livraison `done`), `mortality`, `cull`, `missing`, `temp_out`.

---

## 3. Ventes (Individuelle, Lot, Partielle, Au poids réel & Dérogation sanitaire)

```mermaid
flowchart LR
    DEV["Devis (draft/sent)"] -->|Confirmation| CMD["Commande (sale)<br/>Vérif. dispo + Check sanitaire"]
    CMD -->|Restriction active P1| BLOCK{"Blocage sanitaire (Q-07)"}
    BLOCK -->|Non bloqué| PICK["Bon de livraison (ready)"]
    BLOCK -->|Dérogation Direction/Vétérinaire<br/>+ Motif obligatoire| AUDIT["amanus.audit.log"] --> PICK
    PICK -->|Vente au poids VE007| WEIGH["Saisie actual_weight_kg<br/>Recalcul prix ligne"]
    WEIGH --> DONE["Livraison validée (done)<br/>Sortie cheptel + Décrément lot"]
    PICK -->|Prix fixe / tête / lot| DONE
    DONE --> INV["Facturation sur livré (account.move)"]
```

- **Autorisations** : Commercial crée devis/commande ; Magasinier/Resp. Exploitation saisit poids et valide livraison ; **seul Vétérinaire ou Direction** peut autoriser une dérogation sanitaire (`Q-07`).

---

## 4. Santé : Traitement, Quarantaine et Période d'attente

```mermaid
stateDiagram-v2
    [*] --> planned : Prescription / Programme
    planned --> in_progress : Démarrage + Sortie médicament
    in_progress --> done : Fin traitement (+ Période d'attente P1)
    in_progress --> interrupted : Arrêt motivé
```

- **Quarantaine (`amanus.quarantine` — P1)** : `active` (animal passe en `quarantine`, mouvements de transfert standard et ventes bloqués) → `released` (sortie validée par Vétérinaire/Direction avec date et décision).

---

## 5. Reproduction, Gestation et Mise bas (`P1`)

```mermaid
stateDiagram-v2
    [*] --> suspected : Saillie / Insémination enregistrée
    suspected --> confirmed : Contrôle gestation positif
    suspected --> unconfirmed : Contrôle négatif
    confirmed --> delivered : Mise bas enregistrée (amanus.birth)
    confirmed --> aborted : Interruption / Avortement
```

- **Mise bas (`amanus.birth`)** : enregistrement `born_alive` + `stillborn` → création automatique des nouveau-nés `amanus.animal` (`father_id`, `mother_id`) → suivi jusqu'à `amanus.weaning` (sevrage).

---

## 6. Achats, Réceptions, Distributions alimentaires et Alertes

- **Demande d'achat (`amanus.purchase.request` — P1)** : `draft` → `submitted` → `pending_approval` → `approved` (convertissable en `purchase.order`) ou `refused` / `cancelled`. Seul un approbateur habilité (selon montant/ferme/catégorie) valide `approved`.
- **Réception (`stock.picking`)** : `assigned` → `done` (partielle ou complète) → déclenche l'assistant d'entrée cheptel si achat d'animaux.
- **Distribution alimentaire (`amanus.feed.distribution`)** : `draft` (calcul `theoretical_qty`) → `validated` (vérification stock disponible, génération `stock.move` sortie multi-lots `stock.move.line`) → retour éventuel (`origin_returned_move_id`) ou `cancelled` (interdit après validation sans contre-passation/retour).
- **Alertes (`amanus.alert` — P1)** : `new` → `in_progress` (affectée à un responsable) → `done` ou `ignored` (motif requis si critique).
