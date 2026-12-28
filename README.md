<p align="center"><img src="images/nox.gif" width="110" alt="Nox salue, réfléchit et bondit"></p>

<h1 align="center">Repère</h1>
<p align="center"><strong>Qu’est-ce que je sais encore refaire deux jours après une correction ?</strong></p>
<p align="center">Bureau de révision pour Windows · Prototype 0.1 · Fonctionnement local</p>

![Exercice sur les sommes et indice de Nox dans Repère](images/indice.png)

## De la copie au rappel

J’ai construit Repère pour garder ensemble l’énoncé, le brouillon et le moment précis où une aide a été nécessaire. Pour l’exercice sur les sommes, le premier indice invite à vérifier le dernier rang impair. On peut ensuite masquer l’aide et refaire le calcul.

Deux jours plus tard, le logiciel propose une variante sans montrer le corrigé précédent. Une réponse juste après un indice reste classée « avec aide » et revient le lendemain.

![Variante à froid avec la copie précédente masquée](images/rappels.png)

## Nox, le compagnon de bureau

Nox se pose au bord de la copie ou du graphique. Il suit le pointeur du regard, lève la patte et réagit à la saisie. On peut le déplacer, le réduire avec **Échap** et le rappeler avec **Alt + J**. Les animations sont facultatives.

## Six espaces, une seule fenêtre

L’accueil affiche les résultats personnels. Maths et Rappels portent le parcours de révision. Chat conserve les échanges saisis manuellement. Code présente un exemple de modification. Marchés calcule des statistiques sur une série simulée et permet de tenir un journal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sombre.png">
  <img src="images/marches.png" alt="Analyse de 90 bougies synthétiques par Repère">
</picture>

## Sous le capot

Electron, JavaScript, SQLite, PDF.js et SVG animé. Les tests vérifient notamment la persistance après redémarrage, la validation unique d’un rappel et la restauration des sauvegardes.

Cette vitrine présente des captures de la version Windows avec des données de démonstration. Les sources restent privées. Le prototype fonctionne avec des indices préparés, sans connexion à une IA distante ni à un courtier.
