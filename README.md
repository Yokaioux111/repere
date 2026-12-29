<h1 align="center">Repère</h1>
<p align="center"><strong>Qu’est-ce que je sais encore refaire deux jours après une correction ?</strong></p>
<p align="center">Bureau personnel pour Windows · Version 0.6.0 · IA locale</p>

J’ai créé Repère pour réunir mes révisions, mes documents et mes projets de programmation. L’accueil me permet de chercher une note, de retrouver un exercice et de reprendre une discussion avec Nox.

## Confier une tâche à Nox

![Nox présente les lignes modifiées dans deux fichiers fictifs](images/agent.png)

Dans l’espace Code, je commence par décrire ce que je veux obtenir. Nox peut chercher les fichiers concernés dans le projet et proposer des changements. La discussion affiche les fichiers lus et le nombre de lignes ajoutées et retirées. Je peux ouvrir la comparaison ou rester dans le fil.

Avec **Appliquer et tester**, Repère enregistre les changements puis me demande de confirmer la commande. Je vois la sortie du terminal, le temps écoulé et le résultat. Si un test échoue, Nox peut proposer une correction que je peux accepter ou refuser.

L’éditeur Monaco, les diagnostics, le terminal PowerShell et les comparaisons Git restent accessibles pour examiner le projet en détail.

## Relier les connaissances

![Graphe de onze notes fictives de révision](images/graphe.png)

Dans Mémoire, chaque point représente une note. Je peux déplacer les points, filtrer les voisins d’une notion et ajouter un lien. Le graphe représente les références entre mes notes Markdown. Je choisis celles que Nox peut utiliser dans ses réponses.

## De la copie au rappel

![Nox propose un indice sur les sommes dans un exercice de démonstration](images/tuteur.png)

Sur une somme, Nox peut demander quel est le dernier entier impair à prendre en compte. Je masque l’aide, puis je refais le calcul. Deux jours plus tard, Repère me propose une variante sans afficher la correction précédente. Une réponse juste après un indice reste classée « avec aide ».

La bibliothèque regroupe PDF, images, vidéos et notes Markdown. Je peux en tirer des cartes de révision et les retrouver dans ma séance du jour.

## Composer un terminal de marché

Je demande à Nox une heatmap, les principales poches de liquidité ou les plus grands ordres visibles. La mosaïque juxtapose les panneaux sous le graphique. Chaque niveau du carnet peut être ouvert pour examiner les ordres qui le composent.

Les marchés BTC-USD et ETH-USD utilisent les données publiques de Coinbase. La heatmap repose sur un instantané des ordres visibles. Le profil de volume est estimé à partir des clôtures de bougies. Les contrats ES et NQ disposent d’un mode de simulation. Repère ne passe aucun ordre.

## Construction

Electron, JavaScript et SQLite pour le bureau, Monaco et xterm.js pour l’éditeur, PDF.js et Windows OCR pour les documents. Le modèle Qwen3 4B tourne localement avec Ollama.

Cette vitrine utilise un projet fictif et des exercices de démonstration. Les sources de l’application restent privées.
