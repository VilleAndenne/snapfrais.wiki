# Utilisateurs

## 🎯 Objectif

La section **Utilisateurs** permet de gérer les comptes des personnes ayant accès à l'application. Chaque utilisateur possède un rôle déterminant ses droits et ses accès.

## 📋 Attributs d’un utilisateur

| Champ            | Type           | Description                                                |
|------------------|----------------|------------------------------------------------------------|
| `id`             | Integer        | Identifiant unique de l'utilisateur                        |
| `name`            | String         | Nom de l'utilisateur                                       |
| `email`          | String         | Adresse email utilisée pour la connexion                   |
| `password`   | String (hash)  | Mot de passe sécurisé (stocké sous forme de hash)          |
| `is_admin`   | Boolean | Permet de définir si oui ou non, l'utilisateur peux paramétrer l'instance.          |
| `deleted_at`          | TimeStamp | Indique si et quand l'utilisateur as été supprimé |

## 🔐 Rôles possibles

| Rôle         | Description                                                  |
|--------------|--------------------------------------------------------------|
| `agent`      | Peut créer et soumettre des documents (ex : notes de frais)  |
| `responsable de service` | Peut consulter et valider les demandes                       |
| `admin`      | Accès complet, gestion des utilisateurs et départements      |

## 🔄 Relations

- Un utilisateur appartient à **un ou plusieurs départements**
- Un utilisateur peut soumettre plusieurs formulaires ou documents
