# Veille Automatisée d'Offres Freelance (n8n + Telegram)

## Problème résolu
Chercher manuellement des missions sur plusieurs plateformes fait perdre du temps chaque jour et fait manquer les offres publiées récemment.

## Solution
Ce workflow n8n interroge automatiquement l'API publique de Jobicy chaque matin à 8h00, filtre les offres correspondant à une stack technique précise (Python, React, Full Stack, software, engineer), formate un résumé clair en Markdown et l'envoie directement sur Telegram.

## Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Schedule Trigger** : Exécution quotidienne planifiée.
2. **HTTP Request** : Récupération des offres au format JSON via API REST.
3. **Split Out & Filter** : Extraction des éléments et filtrage insensible à la casse sur les mots-clés.
4. **Code (JavaScript)** : Formatage dynamique du message Telegram (limité aux 10 meilleures offres).
5. **Telegram** : Notification instantanée avec aperçu désactivé.

## Installation & Utilisation
1. Téléchargez le fichier [`workflow.json`](./workflow.json).
2. Dans n8n, cliquez sur **... > Import from File** et sélectionnez le fichier.
3. Configurez vos propres identifiants **Telegram Bot API** et renseignez votre **Chat ID**.
4. Cliquez sur **Publish** pour activer la veille quotidienne.
