# Départements

## 🎯 Objectif

Les **départements** structurent l’organisation en groupes logiques, facilitant la gestion des droits, des validations et des responsabilités hiérarchiques.

## 📋 Attributs d’un département

| Champ              | Type              | Description                                                            |
|--------------------|-------------------|------------------------------------------------------------------------|
| `id`               | Integer           | Identifiant unique du département                                      |
| `name`              | String            | Nom du département (ex : Informatique, RH, Finances)                   |
| `parent_id`        | Integer (nullable)| Identifiant du département parent (hiérarchie)                         |

## 🔄 Relations

- Un département peut avoir **plusieurs utilisateurs**
- Un utilisateur peut appartenir à **plusieurs départements**
- La relation entre utilisateurs et départements utilise une **table pivot** avec un champ `is_head`

## 🔁 Table pivot : `departement_user`

| Champ            | Type     | Description                                      |
|------------------|----------|--------------------------------------------------|
| `user_id`        | Integer  | Identifiant de l'utilisateur                     |
| `departement_id` | Integer  | Identifiant du département                       |
| `is_head`        | Boolean  | Définit si l’utilisateur est responsable du département |

## 🧭 Utilisation

- Permet de refléter une **organisation matricielle** (un utilisateur dans plusieurs départements)
- Permet de désigner un ou plusieurs **chefs de département** via `is_head`
- Utile pour définir des circuits de validation conditionnels selon la structure

## 🌲 Hiérarchie

Les départements peuvent être **imbriqués** via `parent_id` pour former une arborescence. Cette hiérarchie peut être utilisée :
- Pour hériter d’un niveau supérieur de validation
