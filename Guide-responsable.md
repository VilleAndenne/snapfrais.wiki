# Guide Agent validateur

Ce guide s'adresse aux **chefs de département** (agents validateurs) qui valident les notes de frais de leurs subordonnés.

> 👉 Un agent validateur est **aussi** un agent. Pour soumettre vos **propres** notes de frais, consultez le [Guide Agent](Guide-Agent.md).

---

## Sommaire

1. [Qu'est-ce qu'un agent validateur ?](#1-quest-ce-quun-agent-validateur-)
2. [Accéder aux notes à valider](#2-accéder-aux-notes-à-valider)
3. [Examiner une note de frais](#3-examiner-une-note-de-frais)
4. [Valider une note](#4-valider-une-note)
5. [Refuser une note](#5-refuser-une-note)
6. [Workflow hiérarchique](#6-workflow-hiérarchique)
7. [Créer une note pour un subordonné](#7-créer-une-note-pour-un-subordonné)
8. [Notifications et rappels](#8-notifications-et-rappels)
9. [Bonnes pratiques](#9-bonnes-pratiques)

---

## 1. Qu'est-ce qu'un agent validateur ?

Un **agent validateur** (techniquement : *chef de département*) est un utilisateur désigné par l'administration comme responsable d'un ou plusieurs départements. À ce titre, il est habilité à **valider ou refuser** les notes de frais :

- des agents **directement rattachés** à son département ;
- des **chefs des sous-départements** (validation N+1).

Un département peut avoir **plusieurs chefs** : dans ce cas, n'importe lequel peut valider les notes (sauf celles de ses co-chefs).

---

## 2. Accéder aux notes à valider

Deux points d'entrée :

### Depuis le tableau de bord

Dès la connexion, un bloc **Notes à valider** affiche les notes de frais en attente dans votre périmètre.

### Depuis la liste des notes

Cliquez sur **Notes de frais** dans le menu. La liste inclut vos propres notes **et** celles que vous pouvez valider. Utilisez le filtre **À valider** pour n'afficher que ces dernières.

---

## 3. Examiner une note de frais

Cliquez sur une note pour en voir le détail. Vous y trouverez :

- l'**auteur** (agent concerné) et son département ;
- la **date de soumission** ;
- le **formulaire** utilisé ;
- la liste complète des **lignes de frais** ;
- les **justificatifs** téléversés (cliquez pour les prévisualiser) ;
- le **montant total** calculé ;
- l'**historique** des modifications.

### Points à vérifier avant de valider

- [ ] Les **dates** sont cohérentes avec la période déclarée ;
- [ ] Les **trajets** sont plausibles (les adresses correspondent à des déplacements professionnels) ;
- [ ] Les **justificatifs** sont présents et lisibles ;
- [ ] Les **montants** sont conformes aux barèmes ;
- [ ] Les **descriptions** sont suffisantes pour comprendre le contexte.

---

## 4. Valider une note

Si tout est en ordre :

1. Cliquez sur **Valider** en bas de la note.
2. Ajoutez un **commentaire** (optionnel).
3. Confirmez.

La note passe au statut **Validée** :

- l'agent reçoit une notification par e-mail ;
- la note apparaît dans les exports du SRH pour mise en paiement ;
- elle ne peut plus être modifiée (sauf intervention d'un administrateur).

---

## 5. Refuser une note

Si la note présente un problème (pièce manquante, erreur de saisie, frais non éligible…) :

1. Cliquez sur **Refuser**.
2. **Obligatoire** : saisissez un **motif de refus** clair et constructif. Exemples :
   - *Justificatif illisible pour la ligne « parking 12/03 » — merci de rescanner.*
   - *Le trajet du 05/03 n'est pas éligible (déplacement personnel selon le planning).*
   - *Il manque le ticket du repas du 18/03.*
3. Confirmez.

La note repasse chez l'agent :

- il reçoit le motif par e-mail ;
- il peut corriger et resoumettre.

> 💡 Un bon motif de refus évite les allers-retours. Soyez précis sur **ce qui doit changer**.

---

## 6. Workflow hiérarchique

SnapFrais applique un routage automatique des notes de frais selon la structure des départements :

```
                    ┌────────────────────┐
                    │  Direction générale │
                    │   (chef : Alice)    │
                    └─────────┬──────────┘
                              │
                ┌─────────────┴─────────────┐
                │                           │
        ┌───────▼────────┐         ┌────────▼────────┐
        │  Département A │         │  Département B  │
        │  (chef : Bob)  │         │  (chef : Claire)│
        └───────┬────────┘         └─────────────────┘
                │
      ┌─────────┴─────────┐
      │ agents A1, A2, A3 │
      └───────────────────┘
```

### Règles d'escalade

- **Un agent** (A1) soumet → son chef direct (**Bob**) valide.
- **Un chef de département** (Bob) soumet → son supérieur (**Alice**) valide (escalade N+1).
- **Un chef au sommet de la hiérarchie** (Alice, pas de parent) valide ses propres notes s'il est seul chef, **sinon** un de ses co-chefs le fait.
- **Un co-chef ne peut pas valider les notes de son co-chef** (principe de séparation).

### Vous ne pouvez pas valider…

- vos **propres** notes de frais, sauf si vous êtes seul chef racine ;
- les notes de frais de vos **co-chefs** sur le même département ;
- une note déjà **validée** ou **refusée** (seul un administrateur peut rouvrir).

---

## 7. Créer une note pour un subordonné

Dans certaines situations (agent absent, problème d'accès…), vous pouvez créer une note **au nom d'un subordonné** :

1. Allez sur **Notes de frais → Nouvelle note**.
2. Sélectionnez l'**utilisateur concerné** dans le champ dédié (option visible uniquement si vous avez les droits sur cet utilisateur).
3. Complétez et soumettez normalement.

La note est rattachée à l'agent ; votre nom est conservé comme **créateur** pour traçabilité.

> ⚠️ Cette fonctionnalité doit rester exceptionnelle. L'agent doit idéalement créer et soumettre lui-même ses notes.

---

## 8. Notifications et rappels

Dans **Paramètres → Notifications**, vous pouvez activer :

- **Notification de soumission** — un e-mail dès qu'une note arrive dans votre queue de validation ;
- **Rappel de validation** — un e-mail automatique si des notes attendent depuis plusieurs jours.

> 📧 Pensez à garder ces notifications actives pour éviter les retards de paiement côté agents.

---

## 9. Bonnes pratiques

- **Validez rapidement** (idéalement sous 5 jours ouvrés) pour ne pas retarder les remboursements.
- **Prévisualisez systématiquement les justificatifs** avant de valider.
- **Soyez explicite dans les refus** : l'agent doit comprendre *exactement* ce qu'il doit corriger.
- **Communiquez** avec l'agent en cas de doute, plutôt que de refuser.
- **Formez** les nouveaux agents de votre équipe à l'usage de SnapFrais.

---

## Voir aussi

- [Workflow de validation](Workflow-de-validation.md)
- [Guide Agent](Guide-Agent.md) — utile pour comprendre ce que voient vos agents
- [FAQ](FAQ.md)
