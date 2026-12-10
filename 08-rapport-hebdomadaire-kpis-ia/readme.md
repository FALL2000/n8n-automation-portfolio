# 📊 Rapport Hebdomadaire Automatisé des KPIs CRM par IA (n8n + Airtable + Groq + Telegram)

## 🎯 Problème résolu
Les dirigeants et responsables commerciaux passent souvent trop de temps à compiler manuellement leurs chiffres CRM chaque fin de semaine pour identifier les tendances et les opportunités prioritaires.

## 💡 Solution
Ce workflow s'exécute automatiquement chaque vendredi à 17h00 : il extrait l'ensemble des prospects depuis Airtable, calcule les indicateurs clés de performance (volume total, répartition par statut, taux de conversion) en JavaScript pour garantir une précision mathématique absolue, puis confie ces métriques à un LLM (Groq) pour générer un rapport exécutif structuré envoyé sur Telegram.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Schedule Trigger** : Exécution planifiée chaque vendredi à 17h00.
2. **Airtable (Search Records)** : Récupération de l'historique complet des prospects dans la table `Leads`.
3. **Code (JavaScript)** : Agrégation déterministe des données, calcul du taux de conversion et extraction des besoins clients exprimés.
4. **Basic LLM Chain (Groq)** : Analyse qualitative des tendances et formulation de recommandations commerciales actionnables.
5. **Telegram (Send Message)** : Livraison instantanée du rapport hebdomadaire à la direction.

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Connectez votre base Airtable contenant la table `Leads` (`Nom`, `Email`, `Besoin`, `Statut`).
3. Configurez vos identifiants **Airtable**, **Groq API** et **Telegram Bot API**.
4. Cliquez sur **Publish** pour activer la génération automatique des rapports.
