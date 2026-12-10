# 📄 Générateur Automatique de Propositions Commerciales (n8n + Webhook + IA + Telegram)

## 🎯 Problème résolu
La rédaction et le chiffrage de devis sur-mesure après chaque appel découverte ralentissent le cycle de vente et font perdre des opportunités commerciales.

## 💡 Solution
Ce workflow reçoit le brief d'un prospect via un endpoint Webhook (`POST`), structure automatiquement un découpage technique en lots chiffrés avec délais grâce à un LLM (Groq + Structured Output Parser), génère une mise en page HTML professionnelle via JavaScript, la convertit en fichier téléchargeable et l'envoie directement sur Telegram.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Webhook (POST)** : Réception du brief client au format JSON (`client`, `contact`, `projet`, `budget_estime`).
2. **Basic LLM Chain (Groq + Structured Output Parser)** : Décomposition du projet en lots livrables avec estimation budgétaire et planning en JSON strict.
3. **Code (JavaScript)** : Injection des données chiffrées dans un template HTML responsive et génération dynamique du nom de fichier.
4. **Convert to File** : Transformation du code HTML en fichier binaire téléchargeable (`.html`).
5. **Telegram (Send Document)** : Envoi immédiat du devis généré en pièce jointe.
6. **Respond to Webhook** : Confirmation API renvoyée à l'application émettrice.

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Configurez vos identifiants **Groq API** et **Telegram Bot API**.
3. Publiez le workflow et envoyez une requête `POST` avec l'en-tête `Content-Type: application/json` vers `/webhook/generer-devis`.
