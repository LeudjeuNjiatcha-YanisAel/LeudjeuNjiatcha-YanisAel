## Hi there 👋

<!--
**LeudjeuNjiatcha-YanisAel/LeudjeuNjiatcha-YanisAel** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
🎓 Étudiant en informatique, passionné par le développement d'applications,l'administration des reseaux et la sécurité des systèmes.
💻 Je construis des applications web full-stack, des bots intelligents et des outils en Python & JavaScript.
🔐 Intéressé par la sécurité applicative et offensive , l'automatisation et le déploiement cloud (Docker, Render).

### 🛠️ Stack technique
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

### 🚀 Projets phares
- **[OptiManga](https://github.com/LeudjeuNjiatcha-YanisAel/Web-Novel)** — Liseuse web PWA d'anime & manga avec suivi de progression, extensions de sources et export CBZ (JS, PWA).
- **[LMS Pro](https://github.com/LeudjeuNjiatcha-YanisAel/LMS---Pro)** — Plateforme d'apprentissage en ligne complète (étudiants, professeurs, admin, certificats) en PHP/PostgreSQL, Dockerisée et déployable sur Render.
- **[Jarvis](https://github.com/LeudjeuNjiatcha-YanisAel/Jarvis)** — Assistant IA vocal en Python : reconnaissance et synthèse vocales, moteur LLM, contrôle système et compétences modulaires.
- **[StreamLive](https://github.com/LeudjeuNjiatcha-YanisAel/Stream-live)** — Interface moderne de streaming sportif en direct/rediffusion avec React, TypeScript, Tailwind CSS et lecteur HLS.js (sources libres uniquement).
- **[PsychoBot / Bots](https://github.com/LeudjeuNjiatcha-YanisAel/Bot-Telegram)** — Bots Telegram et WhatsApp multifonctions (IA, automatisation, outils de groupe).

### 📫 Me contacter
- LinkedIn : [Ton lien LinkedIn]
- Email pro : [crée une adresse dédiée type yanis.dev@... plutôt que de mettre ton perso]

<!-- Optionnel : décommente quand tu auras quelques badges publics -->
<!-- ### 🏆 GitHub Achievements -->
2. Exemple de README pour un projet épinglé (modèle à adapter à LMS---Pro, Jarvis, etc.)
# LMS Pro — Plateforme d'enseignement en ligne

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1) ![Docker](https://img.shields.io/badge/Docker-ready-2496ED) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow)

Plateforme d'apprentissage (LMS) avec 3 espaces (étudiant, professeur, administrateur), gestion de cours en PDF, évaluations et génération de certificats.

## 📸 Aperçu
![Page d'accueil](./docs/screenshots/accueil.png)
![Tableau de bord](./docs/screenshots/dashboard.png)

## ✨ Fonctionnalités
- Inscription et authentification sécurisée (3 rôles : étudiant, enseignant, admin)
- Consultation de cours et lecteur PDF intégré
- Évaluations, suivi de progression et délivrance de certificats
- Déploiement automatisé via Docker + Render (import du schéma PostgreSQL au premier démarrage)

## 🧰 Stack
PHP · PostgreSQL · HTML/CSS/JavaScript · Docker · Render

## 🚀 Installation rapide (Docker)
\`\`\`bash
git clone https://github.com/LeudjeuNjiatcha-YanisAel/LMS---Pro.git
cd LMS---Pro
cp .env.example .env   # puis remplis les valeurs de ta base locale
docker build -t lms-pro .
docker run -p 8080:80 --env-file .env lms-pro
\`\`\`
Ouvre ensuite `http://localhost:8080`.

## 🔐 Sécurité
Les identifiants et secrets sont lus depuis les variables d'environnement (jamais commités). Les fichiers uploadés par les utilisateurs (`api/uploads/`) ne sont pas versionnés.

## 📄 Licence
Distribué sous licence MIT.
