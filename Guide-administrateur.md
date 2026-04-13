# Guide Administrateur

Ce guide s'adresse aux **administrateurs** de SnapFrais, typiquement les agents du **Service des Ressources Humaines (SRH)**, en charge du paramétrage de la plateforme et du suivi global des notes de frais.

> 👉 Pour l'administration **technique** (impersonation, support, configuration avancée), voir le [Guide Super administrateur](Guide-Super-Admin.md).

---

## Sommaire

1. [Périmètre et prérogatives](#1-périmètre-et-prérogatives)
2. [Gestion des utilisateurs](#2-gestion-des-utilisateurs)
3. [Gestion des départements](#3-gestion-des-départements)
4. [Gestion des formulaires et barèmes](#4-gestion-des-formulaires-et-barèmes)
5. [Supervision des notes de frais](#5-supervision-des-notes-de-frais)
6. [Export pour mise en paiement](#6-export-pour-mise-en-paiement)
7. [Statistiques](#7-statistiques)
8. [Journal d'activité](#8-journal-dactivité)
9. [Notes de version (patch notes)](#9-notes-de-version-patch-notes)
10. [CGU](#10-cgu)

---

## 1. Périmètre et prérogatives

En tant qu'administrateur, vous disposez de **toutes les actions** des rôles Agent et Agent validateur, **plus** :

- création, modification, suppression des **utilisateurs** ;
- gestion de la structure **hiérarchique des départements** ;
- création et paramétrage des **formulaires** et **barèmes** ;
- vision **globale** sur toutes les notes de frais (tous départements) ;
- **validation forcée** et **déverrouillage** (remise en brouillon) d'une note déjà traitée ;
- accès aux **statistiques** et au **journal d'activité** ;
- rédaction des **notes de version** visibles par tous les utilisateurs.

> ⚠️ Vous n'avez **pas** le droit de vous faire passer pour un autre utilisateur (**impersonation**). Cette fonctionnalité est réservée aux super administrateurs.

---

## 2. Gestion des utilisateurs

### Accéder à la liste

Menu : **Utilisateurs**.

La liste affiche, pour chaque utilisateur :

- nom, prénom, e-mail ;
- département(s) de rattachement ;
- rôles (agent, chef de département, administrateur, super administrateur) ;
- statut (actif, supprimé).

### Créer un utilisateur

1. Cliquez sur **Nouveau**.
2. Remplissez le formulaire :
   - **Identité** (nom, prénom, e-mail) ;
   - **Mot de passe initial** (l'utilisateur pourra le changer) ;
   - **Rôles** : cochez *Administrateur* et/ou *Super administrateur* si applicable ;
   - **Départements** : rattachez à un ou plusieurs départements, avec ou sans le rôle de **chef**.
3. Cliquez sur **Créer**.

### Modifier un utilisateur

- Cliquez sur un utilisateur dans la liste.
- Modifiez ses informations, rôles, départements.
- Cliquez sur **Enregistrer**.

### Supprimer (archiver) un utilisateur

Cliquez sur **Supprimer** dans la fiche utilisateur. La suppression est **logique** (soft delete) : l'historique des notes est conservé. L'utilisateur ne peut plus se connecter.

> ℹ️ Pour restaurer un utilisateur supprimé, contactez un super administrateur.

### Import en masse

Pour créer plusieurs utilisateurs à la fois :

1. Menu **Utilisateurs → Importer**.
2. Téléchargez le modèle Excel/CSV proposé.
3. Remplissez une ligne par utilisateur (colonnes : nom, prénom, e-mail, département…).
4. Téléversez le fichier complété.
5. Vérifiez le récapitulatif avant validation.

> ⚠️ Un e-mail déjà existant déclenche une erreur — l'utilisateur n'est pas dupliqué.

---

## 3. Gestion des départements

Menu : **Départements**.

### Structure hiérarchique

Les départements forment un **arbre** : chaque département peut avoir un **parent** et plusieurs **enfants**. Cette structure conditionne le routage de validation des notes de frais ([voir le workflow](Workflow-de-validation.md)).

### Créer un département

1. Cliquez sur **Nouveau département**.
2. Renseignez :
   - **Nom** ;
   - **Département parent** (laisser vide pour un département racine) ;
   - **Chefs** : sélectionnez un ou plusieurs utilisateurs.
3. Cliquez sur **Créer**.

### Modifier un département

- Changer le nom, le parent, ou les chefs.
- Attention : **modifier le parent** modifie le routage des validations **en cours**.

### Supprimer un département

Un département ne peut être supprimé que s'il **n'a plus d'utilisateurs rattachés** ni de sous-département actif. Réaffectez les agents avant.

---

## 4. Gestion des formulaires et barèmes

Menu : **Formulaires**.

### Qu'est-ce qu'un formulaire ?

Un **formulaire** est un **modèle de note de frais** : il définit quels types de coûts peuvent y être ajoutés et avec quels barèmes.

Exemples typiques :

- *Frais de déplacement voiture personnelle*
- *Frais de mission (repas + hébergement)*
- *Frais divers (petit matériel)*

### Créer un formulaire

1. Cliquez sur **Nouveau formulaire**.
2. Renseignez **Nom**, **Description**.
3. Ajoutez un ou plusieurs **types de coûts** :
   - **Nom** du type de coût (ex. *Kilométrique voiture*) ;
   - **Type de calcul** : kilométrique, montant fixe, pourcentage, montant libre ;
   - **Exigences** : justificatif obligatoire ? description obligatoire ?
   - **Barèmes** et leur **période de validité** (voir ci-dessous).
4. Cliquez sur **Créer**.

### Barèmes (tarifs) de remboursement

Pour un type de coût kilométrique par exemple :

| Période | Taux |
|---|---|
| Du 01/07/2023 au 30/06/2024 | 0,4237 €/km |
| Du 01/07/2024 au 30/06/2025 | 0,4170 €/km |
| Du 01/07/2025 au … | (à définir) |

SnapFrais applique **automatiquement le barème en vigueur à la date de la ligne de frais**, pas à la date de soumission.

> 💡 Lors d'un changement de barème légal, ajoutez la nouvelle période **avant** sa date d'entrée en vigueur — les agents n'auront rien à faire.

### Activer / désactiver un formulaire

Un formulaire désactivé **n'apparaît plus** dans la liste lors de la création d'une note, mais les notes existantes continuent de fonctionner normalement.

---

## 5. Supervision des notes de frais

Depuis **Notes de frais**, vous voyez **toutes** les notes, tous départements confondus.

Filtres utiles :

- par **statut** (brouillon, en attente, validée, refusée) ;
- par **département** ;
- par **agent** ;
- par **période** ;
- par **formulaire**.

### Actions d'administration

En tant qu'administrateur, vous pouvez :

- **valider** n'importe quelle note (override hiérarchique, à utiliser avec parcimonie) ;
- **refuser** avec motif ;
- **remettre en brouillon** une note déjà validée ou refusée (pour corriger une erreur après-coup) ;
- **supprimer** une note (avec traçabilité dans le journal d'activité).

> ⚠️ Toute action d'administration est **journalisée** ([voir journal d'activité](#8-journal-dactivité)).

---

## 6. Export pour mise en paiement

Pour transmettre les notes validées à la comptabilité :

1. Menu **Notes de frais → Exporter**.
2. Sélectionnez :
   - la **période** (par ex. le mois écoulé) ;
   - le **département** (ou *Tous*) ;
   - le **statut** (généralement : *Validées*).
3. Cliquez sur **Exporter** et choisissez le format :
   - **Excel** — tableau détaillé pour la comptabilité ;
   - **PDF groupé** — un document par agent ou global.

---

## 7. Statistiques

Menu : **Statistiques** (réservé aux administrateurs).

Indicateurs disponibles :

- **Nombre de notes** soumises / validées / refusées sur une période ;
- **Montant total** remboursé, par mois et par département ;
- **Délai moyen de validation** ;
- **Top agents** par volume de frais ;
- **Répartition** par type de coût (km, repas, parking…).

Filtrez par **année**, **département** ou **formulaire** pour affiner.

---

## 8. Journal d'activité

Menu : **Administration → Journal d'activité**.

Toutes les actions sensibles de la plateforme sont enregistrées :

- création, modification, suppression d'utilisateurs ;
- changement de hiérarchie de département ;
- création et modification de formulaires ou barèmes ;
- actions sur les notes de frais (soumission, validation, refus, suppression).

Pour chaque entrée :

- **date et heure** ;
- **utilisateur** auteur de l'action ;
- **type d'entité** concernée (utilisateur, note, formulaire…) ;
- **détails** du changement (valeur avant/après).

Cliquez sur une ligne pour voir le détail complet.

> 🔍 Cette page est essentielle pour les audits internes et les contrôles de sécurité.

---

## 9. Notes de version (patch notes)

Menu : **Patch notes → Nouvelle note**.

Les notes de version sont affichées automatiquement à tous les utilisateurs à leur prochaine connexion. Utilisez-les pour :

- annoncer une **nouvelle fonctionnalité** ;
- communiquer sur un **correctif important** ;
- rappeler une **procédure** ou une **échéance**.

### Rédiger une note de version

1. **Titre** clair et synthétique.
2. **Contenu** en markdown (listes, gras, liens).
3. **Images** : glissez-déposez des captures d'écran pour illustrer.
4. Cliquez sur **Publier**.

---

## 10. CGU

Les CGU sont modifiables directement dans le code source (fichier `resources/js/Pages/Legal/Terms.vue`). Pour déclencher une **ré-acceptation** par tous les utilisateurs après une mise à jour, mettez à jour la date d'édition des CGU (à demander au service informatique).

---

## Voir aussi

- [Guide Super administrateur](Guide-Super-Admin.md)
- [Workflow de validation](Workflow-de-validation.md)
- [Glossaire](Glossaire.md)
