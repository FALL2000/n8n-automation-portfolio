# 🔍 Enrichissement Automatique de Prospects B2B (n8n + Scraping + IA + Airtable)

## 🎯 Problème résolu
La recherche manuelle d'informations sur chaque prospect avant une campagne de prospection B2B prend des heures et aboutit souvent à des messages génériques à faible taux de réponse.

## 💡 Solution
Ce workflow lit automatiquement une liste de prospects à enrichir depuis Airtable, parcourt chaque site web un par un via une boucle contrôlée, nettoie le code HTML pour optimiser la consommation de tokens, analyse l'activité de l'entreprise via LLM (Groq) et met à jour le CRM avec un résumé métier et une phrase d'accroche personnalisée.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Airtable (Search Records)** : Récupération des entreprises ayant le statut `À enrichir`.
2. **Loop Over Items (Batch Size = 1)** : Traitement séquentiel pour respecter les limites des serveurs cibles et des API IA.
3. **HTTP Request** : Extraction du code source HTML du site web avec gestion d'erreur continue (*Continue on Error*).
4. **Code (JavaScript)** : Suppression des balises `<script>`, `<style>` et HTML via Regex pour isoler le texte pertinent.
5. **Basic LLM Chain (Groq + Structured Output Parser)** : Génération en JSON strict du résumé d'activité et de l'accroche commerciale.
6. **Airtable (Update Record)** : Mise à jour des colonnes `Activite_IA`, `Accroche_Prospection` et passage du statut à `Enrichi`.

## ⚙️ Installation & Utilisation
1. Téléchargez et importez [`workflow.json`](./workflow.json) dans n8n.
2. Créez une table Airtable `Prospection_B2B` avec les colonnes : `Entreprise`, `Site_Web`, `Statut`, `Activite_IA`, `Accroche_Prospection`.
3. Configurez vos identifiants **Airtable** et **Groq API**.
4. Ajoutez vos prospects avec le statut `À enrichir` et lancez le workflow.
