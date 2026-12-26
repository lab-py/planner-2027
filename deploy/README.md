---
title: Planner 2027
emoji: "🗓️"
colorFrom: blue
colorTo: indigo
sdk: docker
pinned: false
---

# Planner 2027

Planner personnel pour l'année 2027 : objectifs, calendrier, suivi quotidien, statistiques,
bilan mensuel, assistant et plan de la journée.

- **Données** : stockées sur ce Space, dans `planner.db` (dossier `/data`), protégées par le mot de passe choisi à la première utilisation.
- **Archives des plans de la journée** : fichiers `plans/plan-*.md` dans le même dossier.
- **Assistant IA (facultatif)** : la clé Groq (ou NVIDIA / Hermes / OpenAI) se saisit dans Réglages ; le plan de la journée est généré et archivé comme plan Markdown.

⚠️ Sur un Space gratuit qui se met en veille, le dossier `/data` est remis à zéro au redémarrage.
Pour garder les données définitivement, ajoutez un **persistent storage** (payant) dans Settings du Space
ou gardez une copie avec **Réglages › Exporter (JSON)**.
