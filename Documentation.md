## Qu'est-ce que c'est ?

L'automotron est un éditeur visuel qui permet de créer des générateurs de texte.

## Comment ça marche ?

Le concept principal est de créer des phrases en reliant des blocs les uns aux autres. Voici un exemple très simple:

<p><img width="825" alt="Capture d’écran 2019-10-19 à 18 00 45" src="https://user-images.githubusercontent.com/1191418/67148013-d2617b00-f29a-11e9-907d-1f7d6142a951.png"></p>

L'exemple ci-dessus est un générateur (ou graph). Lorsqu'il est exécuté dans l'automotron, il produit la phrase

> Un clown saute dans une piscine

Les blocs ci-dessus sont appelés des "conteneurs". Ils contiennent un mot ou un morceau de phrase et peuvent être assemblés pour construire un texte plus long.

Sur les côtés des conteneurs se trouvent des "prises":

<p><img width="635" alt="Capture d’écran 2019-10-19 à 18 11 34" src="https://user-images.githubusercontent.com/1191418/67148177-b7900600-f29c-11e9-8c41-e3d07f805871.png"></p>

- Les prises d'entrée (à gauche) et de sortie (à droite) servent à définir l'ordre des mots de la phrase. Dans l'exemple ci-dessus, la phrase commence au mot "un clown", se poursuit avec "saute", etc... jusqu'au dernier conteneur. Un conteneur non connecté à un autre ne produira aucun texte.
- En haut se trouve la prise du générateur: il n'est possible de connecter que des générateurs sur cette prise. Un générateur alimentera la valeur du conteneur (exemple dans la suite)
- Les deux prises du bas servent à accorder les conteneurs entre eux (voir [Accords entre conteneurs](#accords-entre-conteneurs))

Les conteneurs peuvent être connectés à plusieurs autres, comme ceci:

<p><img width="839" alt="Capture d’écran 2019-10-19 à 18 23 36" src="https://user-images.githubusercontent.com/1191418/67148230-967be500-f29d-11e9-8a1b-2f5999ca05cd.png"></p>

Ce générateur produira soit

> Un clown saute dans une piscine

ou

> Un clown saute dans une bassine

Lorsqu'une prise de sortie est connectée à plusieurs autres conteneurs, le choix de l'un ou l'autre est aléatoire. Il est possible d'en connecter plus que 2.

Pour faire varier la phrase, il est aussi possible d'utiliser des générateurs. Un générateur est un autre type de bloc, qui se connecte aux conteneurs par le dessus. Voici un exemple avec un générateur de type "list":

<p><img width="912" alt="Capture d’écran 2019-10-19 à 18 35 07" src="https://user-images.githubusercontent.com/1191418/67148360-32f2b700-f29f-11e9-944a-7339e4a7afa4.png"></p>

Lorsqu'un conteneur est connecté à un générateur, il ne dispose plus de contenu car ce contenu sera alimenté par le générateur. Le générateur "list" produira un mot au hasard dans la liste.

Un générateur peut alimenter plusieurs conteneurs:

<p><img width="970" alt="Capture d’écran 2019-10-19 à 18 40 23" src="https://user-images.githubusercontent.com/1191418/67148444-f07daa00-f29f-11e9-9989-a8f9e4a25d83.png"></p>

Voilà les principaux éléments qui permette de composer des textes dans l'automotron. Il existe [d'autres types de blocs](#details-des-blocs)


### Comment créer un nouveau générateur

1. Rendez vous sur http://automotron.lipsumar.io
2. Connectez vous (Login) ou créez un compte si vous n'en avez pas encore
3. Cliquez sur le bouton "New generator"
4. Un nouveau graph s'ouvre alors, il contient le conteneur de départ (en vert) 

N'oubliez pas de sauver votre graph avec le bouton "save" en haut à gauche. 

Pour plus de détails sur l'éditeur, voir [Utilisation de l'éditeur](#utilisation-de-l-editeur)

### Utilisation de l'éditeur

#### Créer un conteneur
Pour créer un nouveau conteneur, il suffit de double cliquer sur une partie vide de l'éditeur.

#### Editer un conteneur
Pour modifier la valeur d'un conteneur, il suffit de double cliquer dessus. Une zone de texte s'ouvre alors et permet de modifier le texte. Pour valider, vous pouvez faire `ctrl`+`Enter` ou cliquer à l'extérieur de la zone de texte.

#### Connecter des conteneurs
Pour connecter des conteneurs entre eux, cliquez sur la prise de sortie (à droite), puis sans relacher la souris, allez jusqu'à une prise d'entrée et relâchez la souris.

Si vous relâchez la souris sans vous trouver sur une prise d'entrée, un nouveau conteneur est créé, déjà connecté au précédent.

#### zoom/déplacement
Le déplacement dans l'éditeur se fait comme dans une Google Map: glisser/deposer pour déplacer et scroll pour zoomer.

#### sélectionner des blocs
Un simple clic sur un bloc permet de le sélectionner. Pour ajouter un autre bloc à la sélection, maintenez la touche `Majuscule` enfoncée et cliquez sur un autre bloc.

Il est aussi possible de sélectionner plusieurs blocs d'un coup en dessinant une zone: maintenez `Majuscule` enfoncée puis dessinez une zone avec un glisser/déposer.

#### copier/coller
Une fois un ou plusieurs blocs sélectionnés, il est possible de les copier avec `ctrl`+`C`, puis de les coller avec `ctrl`+`V`.

### Détail des blocs

todo

### Accords entre conteneurs

todo