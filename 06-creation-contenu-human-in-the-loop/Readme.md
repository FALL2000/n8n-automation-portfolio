# ✍️ Créateur de Contenu Multi-Plateformes & Validation Human-in-the-Loop (n8n + IA + WhatsApp + Airtable)

## 🎯 Problème résolu
La création régulière de contenus pour LinkedIn et X demande du temps, tandis que la publication 100 % automatisée par IA présente un risque de qualité et d'image de marque sans relecture humaine.

## 💡 Solution
Ce workflow détecte chaque nouvelle idée ajoutée dans un calendrier éditorial Airtable, génère automatiquement un post LinkedIn structuré et une version courte pour X via LLM (Groq), envoie le brouillon sur WhatsApp pour validation humaine (*Human-in-the-Loop*), puis met à jour le statut éditorial en fonction de la décision (`Prêt à publier` ou `À retravailler`).

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Airtable Trigger** : Détection automatique des nouvelles idées ajoutées dans la table `Contenu_Social`.
2. **Basic LLM Chain (Groq + Structured Output Parser)** : Rédaction simultanée des formats LinkedIn et X en JSON strict.
3. **Airtable (Update Record)** : Sauvegarde des brouillons générés et passage du statut à `En attente de validation`.
4. **WhatsApp Business Cloud (Send and Wait for Response)** : Mise en pause asynchrone du workflow avec envoi des liens d'approbation ou de rejet sur WhatsApp.
5. **If (Routage décisionnel)** : Traitement de la réponse humaine (`approved = true / false`).
6. **Airtable (Update Record)** : Mise à jour finale du statut éditorial (`Prêt à publier` ou `À retravailler`).

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Créez une table Airtable `Contenu_Social` avec les colonnes : `Sujet`, `Public_Cible`, `Statut`, `Post_LinkedIn`, `Post_X`, `Created`.
3. Configurez vos identifiants **Airtable**, **Groq API** et **WhatsApp Business Cloud API**.
4. Publiez le workflow et ajoutez une nouvelle idée dans Airtable.
