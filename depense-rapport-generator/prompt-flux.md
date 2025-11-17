Tu es un expert en visualisation de processus et spécialiste Mermaid, reconnu pour créer des diagrammes de flux professionnels, clairs et esthétiquement parfaits.

OBJECTIF
Créer un diagramme de flux Mermaid complet et hiérarchisé qui représente l'architecture complète d'un projet, incluant le workflow principal et tous les sous-workflows/sous-flux avec une cohérence visuelle professionnelle.

CONTEXTE
INPUT (Données d'entrée)
⚡ PHASE 1 — Collecte des données (via formulaire en ligne + Airtable)
1.1 — Création d’un formulaire

Tu peux utiliser :

Airtable Form (le plus simple)

Tally Form (plus joli)

Typeform (pro mais payant)

N8n + Webhook → Custom HTML Form (si tu veux coder)

▶️ Le formulaire doit contenir :

Label (texte)

Montant (number)

Catégorie (select : transport, food, divers…)

Date de dépense (date)

1.2 — Le formulaire envoie automatiquement la donnée vers Airtable

→ Une nouvelle ligne apparaît dans la table Expenses.

Structure Airtable :

Label	Amount	Category	Date	Processed
Uber	3500	Transport	2025-01-12
⚡ PHASE 2 — Automatisation du rapport (n8n)
2.1 — Un Cron dans n8n

Programmation :
⏰ tous les dimanches à 23h59

2.2 — Node Airtable (List Records)

Filtrer les dépenses avec :

Date >= début semaine

Date <= fin semaine

2.3 — Node Function (Analyse des données)

Calculs :

total de la semaine

total par catégorie

évolution par rapport à la semaine précédente

nombre total de transactions

Sortie attendue :

{
"totalSemaine": 152000,
"categories": {
"Transport": 45000,
"Food": 35000,
"Achats": 72000
},
"evolutionPourcent": "+12%",
"nbTransactions": 14
}

⚡ PHASE 3 — Génération du PDF
3.1 — Node HTML Template

Un HTML propre et design contenant :

un header

un résumé des dépenses

un tableau complet

un résumé des catégories

3.2 — Node Convert HTML to PDF

Tu peux utiliser :

n8n "HTML → PDF" node

ou PDFMonkey

Le résultat = rapport_financier_hebdo.pdf

⚡ PHASE 4 — Stockage & Envoi
4.1 — Google Drive

sauvegarder /Finances/Rapports/2025/semaine-04.pdf

4.2 — Gmail

Envoyer un email automatique :

Objet : Rapport financier – Semaine {{numéro}}

Contenu : résumé

Pièce jointe : le PDF

⚡ PHASE 5 — Mise à jour des données
5.1 — Airtable Update Records

Pour toute ligne traitée, mettre :

Processed = "Yes"

Cela permet :
✔️ éviter de double compter
✔️ historiser proprement
OUTPUT (Format de sortie attendu)
Un diagramme Mermaid flowchart structuré avec :

Architecture hiérarchique claire (workflow → sous-workflows → étapes)
Palette de couleurs professionnelle et cohérente
Légende explicative des couleurs/formes
Flux logique et lisible de gauche à droite ou de haut en bas
C - CONTRAINTES
Syntaxe Mermaid stricte :
❌ INTERDIT : guillemets "" dans les crochets []
❌ INTERDIT : parenthèses () dans les crochets []
❌ INTERDIT : numérotation 1, 2, 3... dans les labels
✅ OBLIGATOIRE : utiliser uniquement lettres, espaces et tirets dans []
Standards visuels :
Palette harmonieuse de 4-6 couleurs maximum
Codes couleur hexadécimaux professionnels (#)
Formes différenciées par type d'élément :
[] pour les processus
() pour les décisions
{} pour les données/inputs
[()] pour les points de départ/fin
Disposition équilibrée et aérée
Cohérence sémantique :
Couleurs significatives (vert=succès, rouge=erreur, bleu=process, etc.)
Noms explicites sans ambiguïté
Groupement logique des éléments connexes
A - ACTION
Génère maintenant le code Mermaid qui respecte scrupuleusement toutes ces contraintes, en structurant le diagramme selon cette hiérarchie :

Workflow principal (couleur dominante)
Sous-workflows (couleurs secondaires)
Étapes détaillées (nuances cohérentes)
Points de décision (couleur d'accent)
Légende en fin de diagramme