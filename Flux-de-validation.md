# Workflow de validation

Cette page décrit le **cycle de vie complet** d'une note de frais dans SnapFrais, depuis sa création jusqu'à son paiement, et les règles de **routage hiérarchique** qui déterminent qui valide quoi.

---

## 1. Les quatre statuts d'une note

```
┌─────────────┐   Soumission   ┌──────────────────────┐  Validation  ┌────────────┐
│  Brouillon  │ ─────────────► │ En attente de        │ ───────────► │  Validée   │
│  (Draft)    │                │ validation (Pending) │              │ (Approved) │
└─────────────┘                └──────────┬───────────┘              └────────────┘
       ▲                                  │
       │         Refus avec motif         │
       └──────────────────────────────────┘
                                          │
                                          ▼
                                  ┌────────────┐
                                  │  Refusée   │
                                  │ (Rejected) │
                                  └────────────┘
```

| Statut | Qui peut la voir ? | Qui peut agir dessus ? |
|---|---|---|
| **Brouillon** | L'auteur + les admins | Auteur : modifier, supprimer, soumettre |
| **En attente de validation** | Auteur + validateurs de la chaîne + admins | Validateur : valider ou refuser. Admin : idem + remise en brouillon |
| **Validée** | Tous les intervenants + admins | Admin : remettre en brouillon (correction post-validation) |
| **Refusée** | Auteur + validateurs + admins | Auteur : modifier et resoumettre. Admin : remettre en brouillon |

---

## 2. Qui valide qui ?

Le routage dépend de la **position hiérarchique** de l'auteur dans les départements.

### Cas 1 — Agent simple

Un agent rattaché à un département, sans rôle de chef, soumet une note.

→ **Tous les chefs de son département direct** peuvent valider (sauf lui-même s'il se trouve être co-chef).

### Cas 2 — Chef de département

Un chef de département soumet une note.

→ **Les chefs du département parent** valident (escalade N+1).

- Si le département n'a **pas de parent** et que le chef est **seul chef**, il peut **valider sa propre note** (cas du directeur général).
- Si le département n'a pas de parent mais a **plusieurs co-chefs**, ce sont les **autres co-chefs** qui valident.

### Cas 3 — Co-chefs

Deux (ou plus) chefs partagent la responsabilité d'un département.

→ Un co-chef **ne peut pas** valider la note de son pair (séparation). C'est un chef du département parent qui intervient.

### Schéma d'exemple

```
              ┌────────────────────────────┐
              │  Direction générale        │
              │  Chefs : Alice             │  ←── valide Bob (chef Dépt. A)
              └─────────┬──────────────────┘
                        │                         ↳  valide Claire (cheffe Dépt. B)
        ┌───────────────┼────────────────┐
        │                                │
 ┌──────▼───────┐                ┌───────▼────────┐
 │ Département A│                │ Département B  │
 │ Chef : Bob   │  ←─ Bob valide │ Chefs :        │
 │              │     Arnaud     │ Claire, David  │ ←─ Claire et David ne valident
 │ Agents :     │     et Béa     │                │    PAS leurs notes mutuelles
 │ Arnaud, Béa  │                │ Agents :       │    (passe par Alice)
 └──────────────┘                │ Chloé, Dora    │
                                 └────────────────┘
```

- Arnaud soumet → validé par **Bob**.
- Bob soumet → validé par **Alice** (parent).
- Claire soumet → validée par **Alice** (co-chef David ne peut pas).
- Chloé soumet → validée par **Claire** ou **David** (co-chefs).
- Alice soumet → Alice est seule cheffe racine → elle se **valide elle-même** (cas de figure à éviter si possible, à privilégier un contrôle croisé).

---

## 3. Étapes détaillées

### Étape 1 — Création (Brouillon)

- L'agent crée une note à partir d'un formulaire.
- Il ajoute lignes de frais et justificatifs.
- La note reste en brouillon tant qu'elle n'est pas soumise.

### Étape 2 — Soumission

- L'agent clique sur **Soumettre pour validation**.
- La note est **figée** : plus aucune modification possible par l'auteur.
- SnapFrais détermine automatiquement le ou les validateurs compétents.
- Chaque validateur concerné reçoit une notification.

### Étape 3 — Validation

Le validateur ouvre la note et choisit :

- **Valider** → la note passe en *Validée* et entre dans les exports du SRH.
- **Refuser** (avec motif obligatoire) → la note repasse en *Refusée* chez l'auteur.

### Étape 4 — Résolution (si refus)

- L'auteur lit le motif.
- Il corrige la note (modification désormais possible).
- Il la **resoumet**.
- Le cycle reprend à l'étape 3.

### Étape 5 — Export et paiement (hors SnapFrais)

- Le SRH exporte les notes validées sur une période (Excel, PDF).
- Le fichier est transmis à la comptabilité.
- Le paiement est effectué selon les cycles de paie internes.

---

## 4. Actions d'administration

Un administrateur peut rompre le cycle standard :

- **Remettre en brouillon** une note *Validée* ou *Refusée* — utile pour corriger une erreur a posteriori.
- **Valider directement** une note en attente, même hors de sa chaîne hiérarchique.
- **Refuser** n'importe quelle note.

Toutes ces actions sont **tracées** dans le [journal d'activité](Guide-Admin.md#8-journal-dactivité).

---

## 5. Notifications par e-mail

| Événement | Destinataire |
|---|---|
| Soumission d'une note | L'auteur (accusé de réception) + validateurs compétents |
| Validation | L'auteur |
| Refus | L'auteur (avec motif) |
| Rappel de validation | Validateurs (si note en attente depuis plusieurs jours) |

Chaque utilisateur peut activer/désactiver ces notifications dans **Paramètres → Notifications**.

---

## 6. Cas particuliers

### Un agent change de département

- Les notes **déjà soumises** conservent leur chaîne de validation initiale.
- Les **nouvelles notes** suivent la nouvelle hiérarchie.

### Un chef de département quitte la plateforme

- Ses subordonnés ne peuvent plus voir leurs notes validées (mais les admins oui).
- **Avant** la suppression, l'administrateur doit **réaffecter** un autre chef au département concerné.

### Un formulaire est désactivé

- Les **notes existantes** continuent de fonctionner normalement.
- Aucune **nouvelle note** ne peut utiliser ce formulaire.

---

## Voir aussi

- [Guide Agent](Guide-Agent.md)
- [Guide Agent validateur](Guide-Agent-Validateur.md)
- [Guide Administrateur](Guide-Admin.md)
- [Glossaire](Glossaire.md)
