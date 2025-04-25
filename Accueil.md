# 🧾 Gestion des Notes de Frais – Ville d’Andenne

Bienvenue sur le dépôt officiel de l’application de **gestion des notes de frais** développée en interne à la Ville d’Andenne. Ce projet est né d’un besoin concret : simplifier, moderniser et automatiser le processus de remboursement des frais professionnels dans une administration communale.

Ce dépôt a vocation à être partagé, adapté et amélioré dans une logique de collaboration entre collectivités.

---

## 🚀 Objectifs du projet

- Dématérialiser les notes de frais (fin du papier et des scans)
- Réduire les délais de traitement et les erreurs de calcul
- Offrir un outil adapté aux réalités des services publics locaux
- Favoriser l'autonomie des agents et des services RH
- Proposer une solution libre, réutilisable et maintenable

---

## 🛠️ Fonctionnalités principales

- 🔐 Authentification sécurisée avec gestion des rôles (agent, responsable, SRH)
- 🧾 Création de frais au **kilomètre**, **forfaitaire** ou **en pourcentage**
- 📍 Calcul automatique des distances via **Google Maps API**
- 📎 Téléversement de justificatifs (PDF, tickets, images…)
- ✅ Validation hiérarchique et envoi automatique au SRH
- 📊 Tableau de bord selon les rôles, avec filtres et historique
- 📤 Export en PDF et Excel
- 🗃️ Archivage numérique par agent et par année

---

## ⚙️ Stack technique

- **Backend** : [Laravel](https://laravel.com/)
- **Frontend** : [Vue.js](https://vuejs.org/) + [Tailwind CSS](https://tailwindcss.com/)
- **Base de données** : PostgreSQL
- **Déploiement** : Laravel Cloud (CI/CD via GitHub Actions)
- **API utilisée** : Google Maps (distance et itinéraires)

---

## 📝 Licence

Ce projet est distribué sous la **licence GNU GPL v3**.

Cela signifie que vous êtes libre :

- d'utiliser ce code,
- de l'étudier et de l’adapter à votre collectivité,
- de le redistribuer (modifié ou non),

…à condition que les versions modifiées soient également publiées sous la même licence.  
👉 [Texte officiel de la licence](https://www.gnu.org/licenses/gpl-3.0.html)

---

## 🤝 Contribuer

Vous êtes une commune, un développeur ou une structure publique intéressée par ce projet ?  
Voici comment participer :

- Proposez des améliorations via des *pull requests*
- Signalez des bugs via les *issues*
- Créez des forks pour adapter l’outil à vos besoins
- Participez à la documentation ou aux tests

Un guide d’installation, de configuration et des schémas de base de données sont disponibles dans les autres pages du Wiki.

---

## 📬 Contact

Développé par **Sébastien Merveille** – Analyste développeur  
📧 [sebastien.merveille@ac.andenne.be](mailto:sebastien.merveille@ac.andenne.be)
