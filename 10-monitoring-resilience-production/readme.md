# 🛡️ Monitoring Global, Journalisation d'Incidents & Résilience API (n8n + Airtable + Telegram)

## 🎯 Problème résolu
En environnement de production, une panne silencieuse (expiration de jeton, indisponibilité d'une API tierce ou erreur serveur) peut interrompre les processus métier d'une entreprise pendant plusieurs jours sans qu'aucune équipe ne soit avertie, entraînant des pertes de données ou de ventes.

## 💡 Solution
Ce système met en place une architecture d'observabilité centralisée et de tolérance aux pannes :
* **Auto-réparation (Retry Logic)** : Configuration de tentatives automatiques espacées (`Retry On Fail`) sur les appels API critiques pour absorber les micro-coupures réseau.
* **Surveillance centralisée (`Error Trigger`)** : Un workflow gardien intercepte automatiquement toute erreur survenue sur l'ensemble des workflows actifs de l'instance.
* **Journal d'audit & Alerte temps réel** : Extraction de la stack trace en JavaScript, archivage structuré dans Airtable et envoi d'une alerte critique sur Telegram avec lien direct vers l'exécution défaillante.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Error Trigger** : Déclencheur global capturant les métadonnées d'exécution lors d'un échec en production.
2. **Code (JavaScript)** : Parsing et nettoyage du nom du workflow, du nœud défaillant, du message d'erreur et de l'URL de diagnostic.
3. **Airtable (Create Record)** : Enregistrement historique dans la table d'audit `Logs_Incidents`.
4. **Telegram (Send Message)** : Notification instantanée destinée à l'équipe technique.

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Créez une table Airtable `Logs_Incidents` (`Date_Incident`, `Workflow_Nom`, `Noeud_En_Erreur`, `Message_Erreur`, `Lien_Execution`).
3. Configurez vos identifiants **Airtable** et **Telegram Bot API**, puis publiez le workflow.
4. Dans les paramètres (**Settings > Error Workflow**) de vos autres workflows en production, sélectionnez ce workflow comme gestionnaire d'erreurs.
