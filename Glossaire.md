# Glossaire

Définitions des principaux termes utilisés dans SnapFrais et dans ce wiki.

---

### Agent

Utilisateur de base de SnapFrais. Tout collaborateur de la Ville d'Andenne disposant d'un compte est un agent. Il peut créer et soumettre ses propres notes de frais. Voir [Guide Agent](Guide-Agent.md).

### Agent validateur (chef de département)

Agent désigné comme **chef** d'un ou plusieurs départements. Il valide ou refuse les notes de frais de ses subordonnés. Voir [Guide Agent validateur](Guide-Agent-Validateur.md).

### Administrateur

Membre du Service des Ressources Humaines (SRH) ou équivalent, disposant de droits étendus : gestion des utilisateurs, départements, formulaires, barèmes, statistiques, journal d'activité. Voir [Guide Administrateur](Guide-Admin.md).

### Super administrateur

Administrateur disposant en plus des fonctionnalités techniques : impersonation, restauration d'utilisateurs supprimés, gestion des appareils mobiles. Voir [Guide Super administrateur](Guide-Super-Admin.md).

---

### Note de frais

Document numérique regroupant les frais professionnels d'un agent sur une période, pour lesquels il demande un remboursement. Une note est basée sur un formulaire et contient une ou plusieurs lignes de frais. Son cycle de vie est décrit dans le [Workflow de validation](Workflow-de-validation.md).

### Ligne de frais (ou *coût*)

Une des entrées détaillées d'une note de frais : un trajet, un ticket de parking, un repas, une indemnité forfaitaire… Chaque ligne est associée à un **type de coût** et, selon les exigences, peut nécessiter un justificatif.

### Justificatif

Fichier (ticket scanné, photo, PDF, facture) téléversé pour **prouver** un frais. Obligatoire ou facultatif selon le type de coût défini dans le formulaire.

### Formulaire

Modèle de note de frais configuré par l'administration. Un formulaire définit :

- quels **types de coûts** sont autorisés ;
- les **exigences** (justificatif obligatoire, description obligatoire…) ;
- les **barèmes** et leurs périodes de validité.

Exemples : *Frais de déplacement voiture*, *Frais de mission*, *Frais divers*.

### Type de coût

Catégorie de ligne de frais au sein d'un formulaire. Chaque type spécifie une méthode de calcul :

- **Kilométrique** — basé sur la distance × barème ;
- **Montant fixe** — somme forfaitaire ;
- **Pourcentage** — calculé sur une base ;
- **Montant libre** — saisi directement par l'agent (ex. : ticket).

### Barème (ou *tarif*)

Taux de remboursement associé à un type de coût, avec une **période de validité**. Exemple : 0,4170 €/km du 1ᵉʳ juillet 2024 au 30 juin 2025. SnapFrais applique automatiquement le barème en vigueur à la **date de la ligne de frais**.

---

### Département

Unité organisationnelle. Les départements forment un **arbre hiérarchique** (parent → enfants). Chaque département peut avoir un ou plusieurs **chefs** qui sont les validateurs naturels des notes des membres.

### Chef de département

Synonyme d'**agent validateur**. Un département peut avoir plusieurs co-chefs.

### Co-chef

Un des chefs d'un département lorsqu'il y en a plusieurs. Un co-chef **ne peut pas valider** les notes d'un autre co-chef du même département (principe de séparation).

### Escalade / validation N+1

Mécanisme par lequel la note d'un chef de département est automatiquement routée vers un chef du **département parent**.

---

### Brouillon

Statut initial d'une note de frais. L'agent peut la modifier et la supprimer librement tant qu'elle est en brouillon. Elle n'est pas visible par le validateur.

### En attente de validation (*Pending*)

Statut d'une note après soumission. L'agent ne peut plus la modifier. Elle est visible par le(s) validateur(s) compétent(s).

### Validée (*Approved*)

Statut d'une note approuvée par son validateur. Elle est prête à être exportée par le SRH pour paiement.

### Refusée (*Rejected*)

Statut d'une note rejetée par son validateur, avec un **motif obligatoire**. L'agent peut la modifier et la resoumettre.

---

### CGU (Conditions Générales d'Utilisation)

Document juridique que chaque utilisateur doit **accepter** avant d'utiliser SnapFrais. Une mise à jour des CGU déclenche une nouvelle acceptation obligatoire.

### Patch note (note de version)

Annonce publiée par les administrateurs, affichée à tous les utilisateurs à leur prochaine connexion. Sert à communiquer les nouveautés, correctifs et informations importantes.

### Journal d'activité (*activity log*)

Historique exhaustif des actions effectuées sur la plateforme (création, modification, suppression d'entités, validation, impersonation…). Accessible aux administrateurs, il sert à l'audit et à la sécurité.

---

### Impersonation

Fonctionnalité permettant à un super administrateur de se **connecter à la place d'un autre utilisateur**, sans connaître son mot de passe, afin de reproduire un problème ou d'aider l'utilisateur. Un bandeau permanent signale la session d'impersonation, qui est intégralement journalisée.

### Soft delete (suppression logique)

Mécanisme par lequel un utilisateur (ou une autre entité) « supprimé » est en fait **archivé** : invisible en usage normal mais restaurable par un super administrateur. Permet de préserver l'intégrité de l'historique.

---

### Laravel, Inertia, Vue, Sanctum

Technologies sur lesquelles SnapFrais est bâti :

- **Laravel** — framework PHP côté serveur ;
- **Inertia.js** — pont entre le serveur Laravel et le frontend Vue ;
- **Vue 3** — framework JavaScript pour l'interface ;
- **Sanctum** — système d'authentification (sessions web + jetons API pour l'app mobile).

Ces détails techniques ne sont pas nécessaires à l'usage quotidien, mais utiles pour contextualiser les échanges avec le service informatique.

---

## Voir aussi

- [Home](Home.md)
- [Workflow de validation](Workflow-de-validation.md)
- [FAQ](FAQ.md)
