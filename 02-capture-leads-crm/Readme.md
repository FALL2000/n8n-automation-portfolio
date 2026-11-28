# 🎯 Capture de Leads & Dédoublonnage CRM (Webhook + Airtable + Telegram)

## 🎯 Problème résolu
Les formulaires de contact génèrent souvent des doublons dans les CRM et nécessitent une réactivité immédiate pour contacter les nouveaux prospects avant la concurrence.

## 💡 Solution
Ce workflow expose un endpoint API sécurisé (`POST`) capable de recevoir les soumissions d'un formulaire web (React, Angular, Tally), de vérifier automatiquement si l'adresse e-mail existe déjà dans Airtable, d'enregistrer uniquement les nouveaux prospects, d'alerter l'équipe sur Telegram et de renvoyer une réponse HTTP structurée (`201` ou `409`).

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Webhook (POST)** : Point d'entrée JSON recevant `nom`, `email` et `besoin`.
2. **Airtable (Search Records)** : Vérification d'unicité sur le champ `Email` avec l'option *Always Output Data*.
3. **If (Routage)** : Séparation entre nouveaux prospects et doublons.
4. **Airtable (Create Record) & Telegram** : Insertion dans le CRM et notification instantanée.
5. **Respond to Webhook** : Réponse API JSON adaptée au statut de la requête.

## ⚙️ Installation & Test
1. Importez [`workflow.json`](./workflow.json) dans n8n.
2. Créez une base Airtable avec une table `Leads` (`Nom`, `Email`, `Besoin`, `Statut`, `Date`).
3. Configurez vos identifiants **Airtable Personal Access Token** et **Telegram Bot API**.
4. Publiez le workflow et testez l'endpoint avec `POST /webhook/nouveau-lead`.
