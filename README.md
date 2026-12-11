# ⚡ Portfolio d'Automatisation & Agents IA avec n8n

Bienvenue sur mon dépôt de workflows **n8n** conçus pour automatiser les opérations métier, l'acquisition client, le traitement documentaire et le support client par Intelligence Artificielle.

Chaque projet inclut le fichier `.json` prêt à importer, une capture d'écran de l'architecture et sa documentation technique.

## 🗂️ Catalogue des 10 Projets

| # | Projet | Stack Technique | Cas d'usage métier |
| :--- | :--- | :--- | :--- |
| **01** | [Veille Automatisée d'Offres Freelance](./01-veille-offres-freelance) | `n8n` `REST API` `JavaScript` `Telegram` | Agrégation quotidienne, filtrage par stack technique et alertes temps réel. |
| **02** | [Capture de Leads & Dédoublonnage CRM](./02-capture-leads-crm) | `Webhook` `Airtable` `Telegram` `REST` | Endpoint API bidirectionnel avec vérification d'unicité et routage conditionnel. |
| **03** | [Extraction & Archivage de Factures PDF](./03-archivage-factures-pdf) | `Telegram` `Binary PDF` `Regex` `Airtable` | Lecture automatique de documents PDF, extraction de montants et classement comptable. |
| **04** | [Trieur & Rédacteur de Demandes Clients IA](./04-tri-et-reponse-ia) | `Webhook` `Groq LLM` `Structured Output` `Switch` | Classification automatique (Devis, Support, Spam) et génération de réponses en JSON strict. |
| **05** | [Enrichissement de Prospects B2B](./05-enrichissement-prospects-b2b) | `Loops` `Web Scraping` `JavaScript` `Groq LLM` `Airtable` | Analyse automatisée de sites web prospects et rédaction d'accroches commerciales. |
| **06** | [Créateur de Contenu & Validation Humaine](./06-creation-contenu-human-in-the-loop) | `Airtable` `Groq LLM` `WhatsApp Cloud API` `HITL` | Rédaction LinkedIn/X avec circuit d'approbation humaine asynchrone sur WhatsApp. |
| **07** | [Agent IA Service Client avec Mémoire & RAG](./07-agent-ia-service-client-rag) | `AI Agent` `Vector Store` `Cohere Embeddings` `Telegram` | Assistant autonome connecté à une base de connaissances vectorielle avec mémoire par session. |
| **08** | [Rapport Hebdomadaire des KPIs CRM par IA](./08-rapport-hebdomadaire-kpis-ia) | `Schedule` `Airtable` `JavaScript` `Groq LLM` `Telegram` | Calcul déterministe des taux de conversion et synthèse stratégique hebdomadaire. |
| **09** | [Générateur de Propositions Commerciales](./09-generateur-propositions-commerciales) | `Webhook` `Groq LLM` `HTML/Binary` `Telegram` | Chiffrage automatique en lots et génération de devis téléchargeables à partir d'un brief. |
| **10** | [Monitoring Global & Résilience Production](./10-monitoring-resilience-production) | `Error Trigger` `Retry Logic` `Airtable` `Telegram` | Observabilité centralisée, journalisation des incidents et alertes DevOps temps réel. |

## 🛠️ Compétences démontrées
* **Architecture & Intégrations** : Webhooks bidirectionnels, APIs REST, gestion des erreurs, retries et traitement de fichiers binaires.
* **Ingénierie IA** : Agents autonomes, RAG (Retrieval-Augmented Generation), embeddings vectoriels, mémoire conversationnelle et *Structured Output Parsing*.
* **Logique Métier & Data** : Manipulation de données complexes en JavaScript, dédoublonnage CRM, validation *Human-in-the-Loop* et reporting KPI.
