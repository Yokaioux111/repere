<h1 align="center">Repère</h1>
<p align="center"><strong>Qu’est-ce que je sais encore refaire deux jours après une correction ?</strong></p>
<p align="center">Bureau personnel pour Windows · Version 0.5.0 · IA locale</p>

J’ai créé Repère pour réunir mes révisions, mes documents et mes projets de programmation. Nox, le compagnon du bureau, peut donner un indice, transformer un document en carte de révision ou proposer une modification de code.

## Programmer avec Nox

![Un projet JavaScript de démonstration ouvert dans l’atelier Code](images/atelier.png)

Un dossier, un éditeur et une conversation sur le même écran. Je sélectionne une fonction, j’ajoute son fichier de tests avec **@** et je demande à Nox de préparer un changement. Je peux comparer chaque proposition avec l’original, l’accepter ou la refuser avant d’enregistrer.

- Éditeur Monaco, recherche dans le projet, diagnostics et vue scindée
- Questions, plans, revue de code et modifications sur plusieurs fichiers
- Suggestions au curseur, historique des changements et restauration pendant la session
- Terminal PowerShell, comparaison Git et commits locaux
- Règles et discussions mémorisables séparément pour chaque projet

## De la copie au rappel

![Nox propose un indice sur les sommes dans un exercice de démonstration](images/tuteur.png)

Sur une somme, Nox peut demander quel est le dernier entier impair à prendre en compte. Je masque l’aide, puis je refais le calcul. Deux jours plus tard, Repère me propose une variante sans afficher la correction précédente. Une réponse juste après un indice reste classée « avec aide ».

La bibliothèque regroupe PDF, images, vidéos et notes Markdown. Je peux en tirer des cartes de révision, retrouver les notions liées dans le graphe de mémoire et choisir les notes que Nox utilise dans le chat.

## Observer les marchés

Le graphique de Repère affiche les bougies publiques de Coinbase pour BTC-USD et ETH-USD. Des panneaux permettent d’examiner la profondeur, le spread et les ordres agrégés par prix. Les contrats ES et NQ disposent d’un mode de simulation. Repère ne passe aucun ordre.

## Construction

Electron, JavaScript et SQLite pour le bureau, Monaco et xterm.js pour l’éditeur, PDF.js et Windows OCR pour les documents. Le modèle Qwen3 4B tourne localement avec Ollama.

Cette vitrine utilise un projet fictif et un exercice de démonstration. Les sources de l’application restent privées.
