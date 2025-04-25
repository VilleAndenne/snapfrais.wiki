# ⚙️ Installation de l'application de gestion des notes de frais

Bienvenue dans la documentation d’installation de l’application de gestion des notes de frais développée par la Ville d’Andenne. Ce guide vous accompagne pas à pas pour cloner, configurer et lancer le projet en local ou sur un serveur de production.

---

## 📦 Prérequis

Avant de commencer, assurez-vous d’avoir les outils suivants installés :

### Backend
- PHP >= 8.1
- Composer
- PostgreSQL ou MariaDB (selon votre config `.env`)
- Laravel CLI (facultatif, mais pratique)

### Frontend
- Node.js >= 18
- npm ou yarn

### Outils recommandés
- Git
- Visual Studio Code / PHPStorm
- Postman (pour tester les routes API)
- Docker (optionnel)

---

## 🚀 Étapes d’installation en local

### 1. Cloner le projet

```bash
git clone https://github.com/VilleAndenne/snapfrais.git
cd snapfrais
```
__OU__
```bash
git clone git@github.com:VilleAndenne/snapfrais.git
cd snapfrais```
*pour linux*

### 2. Installer les dépendances PHP

```bash
composer install
```

### 3. Installer les dépendances front-end

```bash
npm install
```

### 4. Copier et configurer le `.env`

```bash
cp .env.example .env
```

Dans le fichier `.env`, configurez :
- Les accès à la base de données
- Votre clé google maps api
- Les paramètres de mailing.

### 5. Générez la clé de votre application laravel

```bash
php artisan key:generate
```
__IMPORTANT__ : Les données utilisateurs sont chiffrés via cette clé. Toute modification entrenera une perte des données.

### 6. Créez la base de données et lancez les migrations

```bash
php artisan migrate --seed --force
```
*assurez vous que la base de données configurée dans le `.env` est bien existante.

### 7. Compilez les assets front-end

```bash
npm run build
```

### 8. Lancez le serveur de développement local

```bash
php artisan serve
```

### Identifiants par défaut : 

```
Email : admin@ac.andenne.be
Mot de passe : password
```
| 🔐 Mot de passe à changer en production

## Déploiement

| Plus d'information sur le déploiement pour plus de détails.