# SnapFrais — Wiki utilisateur

Bienvenue dans la documentation utilisateur de **SnapFrais**, la plateforme de gestion des notes de frais de la Ville d'Andenne.

SnapFrais permet aux agents communaux de déclarer leurs frais professionnels (déplacements, achats, indemnités, etc.), à leurs responsables hiérarchiques de les valider, et au service des Ressources Humaines (SRH) de piloter l'ensemble du processus.

---

## À qui s'adresse ce wiki ?

Ce wiki est destiné aux **utilisateurs métier** de SnapFrais. Choisissez votre guide selon votre rôle :

| Rôle | Description | Guide |
|---|---|---|
| 👤 **Agent** | Déclare ses propres notes de frais | [Guide Agent](Guide-Agent.md) |
| ✅ **Agent validateur** | Valide les notes de frais de ses subordonnés | [Guide Agent validateur](Guide-Agent-Validateur.md) |
| 🛠️ **Administrateur** | Gère les utilisateurs, départements, formulaires, barèmes | [Guide Administrateur](Guide-Admin.md) |
| 🔧 **Super administrateur** | Administration technique, impersonation, support | [Guide Super administrateur](Guide-Super-Admin.md) |

---

## Pages utiles

- [Premiers pas](Premiers-pas.md) — connexion, CGU, profil, notifications
- [Workflow de validation](Workflow-de-validation.md) — cycle de vie d'une note de frais
- [FAQ](FAQ.md) — questions fréquentes
- [Glossaire](Glossaire.md) — définitions des termes métier

---

## Qu'est-ce qu'une « note de frais » dans SnapFrais ?

Une **note de frais** regroupe, pour une période donnée, l'ensemble des frais qu'un agent a engagés dans le cadre de son activité professionnelle et dont il demande le remboursement.

Chaque note de frais :

- s'appuie sur un **formulaire** (modèle prédéfini par l'administration) ;
- contient une ou plusieurs **lignes de frais** (kilomètres parcourus, ticket de parking, repas, etc.) ;
- peut nécessiter des **justificatifs** (photos, PDF, tickets scannés) ;
- suit un **workflow de validation hiérarchique** : brouillon → soumise → validée ou refusée.

---

## Principaux concepts

- **Formulaire** : modèle de note de frais configuré par l'administration (par ex. « Frais de déplacement voiture », « Frais de mission »). Chaque formulaire définit les types de coûts acceptés et les barèmes appliqués.
- **Barème** : montant de remboursement associé à un type de coût, avec des périodes de validité (par ex. 0,4170 €/km du 1ᵉʳ juillet 2024 au 30 juin 2025).
- **Département** : unité organisationnelle hiérarchique (un département peut avoir un ou plusieurs chefs et des sous-départements).
- **Chef de département** : agent validateur d'un département, responsable de valider les notes de frais des membres.
- **Impersonation** : fonctionnalité réservée au support qui permet à un super administrateur de se connecter temporairement « à la place » d'un utilisateur pour diagnostiquer un problème.

---

## Besoin d'aide ?

- Consultez d'abord la [FAQ](FAQ.md).
- Pour une question métier (barème, validation, refus…) : contactez le service RH.
- Pour un bug ou une question technique : contactez le support informatique.
