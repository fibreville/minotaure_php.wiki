# Résumé

Minotaure (anciennement ATRPG) permet à un Maître du Jeu de faire une grande aventure avec beaucoup de joueurs.
FibreTigre a écrit le prototype en PHP et l'a utilisé, puis plusieurs autres MJ continuent de proposer des aventures sur twitch.
Il permet d'avoir une variété de joueurs (souvent un équilibre entre 2 stats), des PV, des équipements, des capitaines et des traîtres.


# Résumé vidéo des fonctionnalités

[![Voir la vidéo sur youtube](https://img.youtube.com/vi/XGU3_dczcNE/mqdefault.jpg)](https://youtu.be/XGU3_dczcNE)

# Pour tout le monde

## Créer un personnage 

Cliquer sur "Création de personnage" après avoir rejoins la page internet communiquée. Rentrer un nom (simple, 10-12 caractères maximum) et un mot de passe (simple et différent de vos mots de passes habituels).
Le personnage peut avoir des caractéristiques (esprit et corps par défaut) et ses PV seront définis comme étant 5 + 0 à 5 (donc de 5 à 10)

## Reprendre l'aventure

Cliquer sur "reprendre l'aventure" et renseigner le nom du personnage et le mot de passe précédemment renseignés.

## Se déconnecter

## Passer en dark/light mode

# Pour le MJ

En accédant à l'outil via le compte Admin, permet de rejoindre la page spéciale du MJ.

## Configurer l'aventure

Dans "Paramètres", possibilité de renseigner/modifier les points suivants :
 - Le nom de l'aventure
 - Adresse url qui est présentée sur la page principale (pour que les viewers voient l'url)
 - Le nom de la première caractéristique (esprit/malin par défaut)
 - Le nom de la seconde caractéristique (corps/fort par défaut)
 - Enregistrer/détruire l'aventure

## Lancer un sondage

Cliquer sur sondage.
Première étape : choisir un intitulé (exemple : "Comment réagir à l'attaque")
Deuxième étape : renseigner les différents choix du sondage (exemple : "Contre-Attaquer"/"Fuir"/"Faire une diversion")
Troisième étape : cliquer sur "Délibérer" pour envoyer le sondage chez les joueurs. Le MJ verra le résultat du sondage sur son écran. Le vote qui a le plus de voix apparait en vert. Il est aussi indiqué un % des votants pour savoir où l'on se trouve. Il est possible de "Terminer le sondage", dans ce cas le sondage disparaitra et les joueurs ne pourront plus voter. Il faut bien faire attention à regarder la réponse majoritaire avant de cliquer sur "Terminer le sondage".

## Faire passer une épreuve

Faire passer des tests à tout ou partie de la population (en utilisant un tag, des numéros...). Le test peut être plus ou moins difficile (en réglant la difficulté), et être réalisé sur l'une des deux caractéristiques. L'échec du test pour avoir un effet (baisse/augmentation d'une caractéristique ou de la vie).
Lorsque l'épreuve est passée, les personnages ayant réussis sont affichés en vert et les personnages ayant échoués sont affichés en rouge. Les personnages n'ayant pas participé à l'épreuve restent en gris/blanc.

## Attribuer du loot

Permet d'attribuer des objets avec une description spécifique (champ libre) qui donne un bonus/malus à une caractéristique (esprit/corps/PV)
Il n'y a actuellement pas de limite au nombre d'objets que peut posséder un personnage.

## Attribuer des tags

## Nommer un leader / un traitre au hasard

Nommer un leader (aléatoire) : le pouvoir du leader est d'imposer sa décision lors d'un sondage. Lorsqu'il utilise son pouvoir (facultatif) lors d'un sondage et sélectionne l'une des réponses possibles, le choix est considéré comme ayant obtenu la majorité. Le leader "force" donc le résultat d'un sondage. Penser à changer de leader après que le leader a utilisé son pouvoir.
Nommer un traitre (aléatoire) :  le pouvoir du traitre permet de rayer l'un des choix lors d'un sondage. Le choix supprimé ne sera pas pris en compte dans les résultats du sondage. L'utilisation de son pouvoir est facultatif et se fait à la place de l'utilisation de son vote.

## Désigner un personnage au hasard

Permet de désigner quelqu'un au hasard pour ensuite lui faire passer une épreuve ou lui attribuer du loot.
Possibilité de désigner au hasard parmi tous les joueurs, parmi une catégorie (forts/mains), parmi un tag.

## Remettre l'aventure à zéro

Dans paramètres => "Détruire l'aventure"