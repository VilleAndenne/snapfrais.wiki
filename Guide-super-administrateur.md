# Guide Super administrateur

Ce guide s'adresse aux **super administrateurs** de SnapFrais, responsables de l'**administration technique** de la plateforme.

> 👉 Les fonctionnalités **fonctionnelles** (gestion des utilisateurs, formulaires, départements…) sont décrites dans le [Guide Administrateur](Guide-Admin.md). Ce guide se concentre sur ce qui est **spécifique** au super admin.

---

## Sommaire

1. [Qu'est-ce qu'un super administrateur ?](#1-quest-ce-quun-super-administrateur-)
2. [Gestion des rôles super administrateur](#2-gestion-des-rôles-super-administrateur)
3. [Impersonation (se connecter à la place d'un utilisateur)](#3-impersonation-se-connecter-à-la-place-dun-utilisateur)
4. [Restauration d'utilisateurs supprimés](#4-restauration-dutilisateurs-supprimés)
5. [Application mobile](#5-application-mobile)
6. [Support aux utilisateurs](#6-support-aux-utilisateurs)
7. [Considérations de sécurité](#7-considérations-de-sécurité)

---

## 1. Qu'est-ce qu'un super administrateur ?

Un **super administrateur** est un administrateur avec **deux prérogatives supplémentaires** :

- **Impersonation** : se connecter temporairement à la place d'un autre utilisateur pour diagnostiquer un problème ou accompagner un agent.
- **Administration technique** : gestion des appareils mobiles, restauration d'utilisateurs, accès aux configurations avancées.

Un super administrateur **ne peut pas être impersonifié** (sécurité).

Typiquement, ce rôle est attribué à :

- un ou deux **référents techniques** du service informatique ;
- le **référent applicatif** désigné.

> ⚠️ Le rôle super administrateur donne des pouvoirs étendus. Limitez le nombre de titulaires au strict nécessaire.

---

## 2. Gestion des rôles super administrateur

Pour promouvoir ou rétrograder un utilisateur :

1. Menu **Utilisateurs**, ouvrez la fiche de l'utilisateur.
2. Cochez (ou décochez) **Super administrateur**.
3. Enregistrez.

> 📒 Cette action est consignée dans le [journal d'activité](Guide-Admin.md#8-journal-dactivité).

---

## 3. Impersonation (se connecter à la place d'un utilisateur)

### À quoi ça sert ?

L'impersonation permet de **voir exactement ce que voit un utilisateur** dans son interface, sans connaître son mot de passe. Utile pour :

- diagnostiquer un bug qu'un agent n'arrive pas à reproduire ;
- aider un agent à remplir sa note de frais ;
- auditer des droits (cet utilisateur voit-il des choses qu'il ne devrait pas voir ?).

### Comment l'utiliser ?

1. Menu **Utilisateurs**, ouvrez la fiche de l'utilisateur cible.
2. Cliquez sur **Se connecter en tant que**.
3. Vous êtes redirigé vers le tableau de bord **de l'utilisateur**, avec **son** identité et **ses** droits.
4. Un **bandeau permanent** rappelle que vous êtes en mode impersonation.

### Comment arrêter l'impersonation ?

Cliquez sur **Quitter l'impersonation** dans le bandeau. Vous retrouvez votre session habituelle.

### Règles importantes

- ✅ Vous pouvez impersonifier **n'importe quel utilisateur**, y compris les autres administrateurs.
- ❌ Vous **ne pouvez pas** impersonifier un autre super administrateur.
- ❌ Vous **ne pouvez pas** être impersonifié vous-même.
- 📒 Chaque démarrage et arrêt d'impersonation est **journalisé**.
- 🚫 Pendant l'impersonation, **n'effectuez aucune action métier** (validation de note, modification de données…) sauf si l'utilisateur vous l'a explicitement demandé. Préférez observer, puis guider.

> ⚠️ L'impersonation est un **outil de support**, pas un outil d'administration déguisée. Toute dérive peut être tracée dans le journal d'activité.

---

## 4. Restauration d'utilisateurs supprimés

Les utilisateurs supprimés par un administrateur sont en fait **archivés** (soft delete). Pour les restaurer :

1. Depuis la liste des utilisateurs, activez le filtre **Inclure les utilisateurs supprimés**.
2. Ouvrez la fiche de l'utilisateur à restaurer.
3. Cliquez sur **Restaurer**.

L'utilisateur retrouve son accès et son historique de notes intact.

---

## 5. Application mobile

Un client mobile (Expo/React Native) accompagne la plateforme web pour permettre aux agents de **scanner des justificatifs** et **saisir des notes de frais** depuis le terrain.

En tant que super administrateur, vous pouvez :

- consulter la liste des **appareils mobiles** enregistrés et leurs utilisateurs associés ;
- **révoquer** un appareil compromis ou perdu (déconnexion forcée).

> 📱 L'application mobile s'authentifie via **Laravel Sanctum** (jetons d'API). La révocation d'un jeton déconnecte immédiatement l'appareil.

---

## 6. Support aux utilisateurs

Procédure recommandée lorsqu'un utilisateur signale un problème :

1. **Vérifier** dans le [journal d'activité](Guide-Admin.md#8-journal-dactivité) les actions récentes de l'utilisateur.
2. **Demander** une capture d'écran et l'URL de la page.
3. **Impersonifier** l'utilisateur si nécessaire pour reproduire le problème.
4. **Consigner** la résolution (ticket interne, commentaire…).
5. Si c'est un **bug** : ouvrir un ticket sur le dépôt GitHub `VilleAndenne/snapfrais`.
6. Si c'est un **besoin d'évolution** : transmettre au service informatique pour priorisation.

---

## 7. Considérations de sécurité

### Bonnes pratiques

- 🔐 Utilisez un **mot de passe fort** et **unique** pour SnapFrais.
- 🔐 Activez un **gestionnaire de mots de passe** pour stocker vos accès.
- 👥 **Limitez** le nombre de super administrateurs (idéalement 2 ou 3 maximum).
- 📒 **Auditez** périodiquement le journal d'activité, particulièrement les actions d'impersonation.
- 🚪 **Déconnectez-vous** systématiquement en fin de session, surtout sur un poste partagé.
- 🚫 Ne **partagez jamais** vos identifiants, même temporairement — préférez un compte dédié pour chaque personne.

### En cas de compte compromis

1. Changez immédiatement **votre** mot de passe.
2. Révoquez les **appareils mobiles** suspects.
3. Consultez le journal d'activité pour **identifier les actions frauduleuses**.
4. Prévenez le service informatique et la hiérarchie.

### Sauvegarde & récupération

La restauration des données (base de données, fichiers téléversés) est gérée par le service informatique. Reportez-vous aux procédures internes d'exploitation.

---

## Voir aussi

- [Guide Administrateur](Guide-Admin.md)
- [Workflow de validation](Workflow-de-validation.md)
- [FAQ](FAQ.md)
