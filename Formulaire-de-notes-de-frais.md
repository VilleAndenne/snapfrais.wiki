# ✅ Gérer un formulaire de **notes de frais**

Pour créer un nouveau formulaire de notes de frais, connectez-vous avec un **compte administrateur**, puis rendez-vous dans le menu :

**Formulaires** > **Créer un nouveau formulaire**

![image](https://github.com/user-attachments/assets/c334b718-c45c-40c7-b3ce-9947834230a6)  
*Vous devriez voir l’écran suivant.*

---

## 🎯 Objectif du formulaire

Chaque formulaire représente un **type de note de frais** (par exemple : *mission*, *trajet domicile-travail*, etc.).

Dans ce formulaire, vous pouvez définir différents **types de coûts** que les utilisateurs pourront sélectionner lorsqu'ils rempliront leur note de frais.

### ✍️ Exemple

**Formulaire :** Frais de mission  
**Types de coûts associés :**
- Abonnement social (train, bus)
- Déplacement en véhicule personnel

---

## ⚙️ Configuration des types de coûts

Chaque type de coût peut être configuré de **trois manières** :

### 1. 🚗 Kilométrage
- Vous définissez un **taux de remboursement** en centimes par kilomètre (ex. : 0,22 €/km).
- L’utilisateur renseigne son trajet.
- L’application calcule automatiquement la distance via Google Maps et applique le taux.

### 2. 📊 Pourcentage
- Vous indiquez un **pourcentage de remboursement** (ex. : 88%).
- L’utilisateur saisit un montant, et l’application calcule la somme remboursée selon le pourcentage défini.

### 3. 💵 Coût fixe
- Vous définissez un **montant fixe** (ex. : 10 €).
- Ce montant sera ajouté automatiquement à la note de frais si l'utilisateur sélectionne ce coût.

---

## 📅 Définition des taux de remboursement

Vous pouvez définir plusieurs taux de remboursement pour chaque type de coût.

- Chaque taux comprend une **date de début** (obligatoire) et une **date de fin** (facultative).
- Lors de la saisie d'un coût, l'utilisateur devra indiquer la **date concernée**.
- L’application appliquera automatiquement le **taux en vigueur** à cette date.

---

## 📎 Prérequis (facultatifs)

Pour chaque type de coût, vous pouvez exiger des **justificatifs** :

- 🧾 **Fichier** : par exemple, un ticket de caisse
- 📝 **Texte** : par exemple, une justification écrite

---

N’hésite pas à me dire si tu veux que je l’adapte à un guide utilisateur ou à une documentation technique !
