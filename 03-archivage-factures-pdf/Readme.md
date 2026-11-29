# 📄 Extraction & Archivage Comptable de Factures PDF (n8n + Telegram + Airtable)

## 🎯 Problème résolu
La saisie manuelle des factures et reçus PDF dans un tableau de suivi comptable est lente, répétitive et source d'erreurs.

## 💡 Solution
Ce workflow automatise le traitement administratif : dès qu'une facture PDF est envoyée à un bot Telegram dédié, n8n vérifie le format du fichier, extrait son contenu textuel binaire, détecte automatiquement le montant total par expression régulière, archive les données dans Airtable et renvoie une confirmation instantanée.

## 🛠️ Architecture du workflow
![Aperçu du workflow](./screenshot.png)

1. **Telegram Trigger** : Réception de documents envoyés au bot avec téléchargement binaire activé.
2. **If (Validation MIME)** : Filtrage strict des fichiers `application/pdf`.
3. **Extract from File** : Parsing du contenu textuel brut du document PDF.
4. **Code (JavaScript)** : Extraction intelligente du montant (`€`, `$`, `FCFA`, `XAF`) via Regex et nettoyage du texte.
5. **Airtable (Create Record)** : Enregistrement structuré dans la table comptable `Factures`.
6. **Telegram** : Notification de confirmation à l'expéditeur.

## ⚙️ Installation & Utilisation
1. Importez [`workflow.json`](./workflow.json) dans n8n.
2. Créez une table Airtable `Factures` avec les colonnes : `Fichier`, `Montant_Detecte`, `Extrait_Texte`, `Date_Reception`.
3. Configurez vos identifiants **Telegram Bot API** (avec tunnel HTTPS en local) et **Airtable**.
4. Publiez le workflow et envoyez une facture PDF à votre bot.
