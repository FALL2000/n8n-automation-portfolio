# 🤖 Agent IA Service Client avec Mémoire & Base de Connaissances RAG (n8n + Telegram + Vector Store)

## 🎯 Problème résolu
Les chatbots classiques suivent des scénarios rigides et ne comprennent pas les demandes variées des clients. À l'inverse, un LLM standard sans contexte risque d'inventer de faux tarifs ou d'oublier le fil de la conversation.

## 💡 Solution
Ce workflow déploie un **Agent IA autonome** sur Telegram capable de répondre 24h/24 aux questions des clients en s'appuyant strictement sur le catalogue et les tarifs de l'entreprise grâce à une architecture **RAG (Retrieval-Augmented Generation)**, tout en conservant l'historique des échanges propre à chaque utilisateur.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

### Bloc A : Ingestion automatique de la base de connaissances
1. **n8n Trigger (Workflow Activated)** : Charge automatiquement la base de connaissances en mémoire dès l'activation ou le redémarrage de l'instance.
2. **Simple Vector Store (Insert Documents)** & **Embeddings Cohere** : Découpage et vectorisation multilingue (`embed-multilingual-v3.0`) du catalogue et des conditions commerciales.

### Bloc B : Agent conversationnel temps réel
3. **Telegram Trigger** : Réception instantanée des messages clients.
4. **AI Agent** : Orchestrateur central propulsé par **Groq Chat Model**.
5. **Simple Memory** : Isolation et sauvegarde de l'historique de conversation par identifiant unique (`chat.id`).
6. **Vector Store Tool** : Outil de recherche sémantique interrogé par l'agent avant chaque réponse sur les prix ou délais.
7. **Telegram (Send Message)** : Envoi de la réponse contextualisée au client.

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Configurez vos identifiants **Telegram Bot API**, **Groq API** et **Cohere API**.
3. Personnalisez le texte du catalogue dans le nœud **Default Data Loader**.
4. Cliquez sur **Publish** pour vectoriser les données et activer le bot.
