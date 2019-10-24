* [Qu'est-ce que c'est ?](#quest-ce-que-cest-)
* [Comment ça marche ?](#comment-%C3%A7a-marche-)
* [Comment créer un nouveau générateur](#comment-cr%C3%A9er-un-nouveau-g%C3%A9n%C3%A9rateur)
* [Utilisation de l'éditeur](#utilisation-de-l%C3%A9diteur)
* [Accords entre conteneurs](#accords-entre-conteneurs)
* [Détail des blocs](blocs)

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

Voilà les principaux éléments qui permette de composer des textes dans l'automotron. Il existe [d'autres types de blocs](blocs)


## Comment créer un nouveau générateur

1. Rendez vous sur http://automotron.lipsumar.io
2. Connectez vous (Login) ou créez un compte si vous n'en avez pas encore
3. Cliquez sur le bouton "New generator"
4. Un nouveau graph s'ouvre alors, il contient le conteneur de départ (en vert) 

N'oubliez pas de sauver votre graph avec le bouton "save" en haut à gauche. 

Pour plus de détails sur l'éditeur, voir [Utilisation de l'éditeur](#utilisation-de-l-editeur)

## Utilisation de l'éditeur

### Créer un conteneur
Pour créer un nouveau conteneur, il suffit de double cliquer sur une partie vide de l'éditeur.

### Editer un conteneur
Pour modifier la valeur d'un conteneur, il suffit de double cliquer dessus. Une zone de texte s'ouvre alors et permet de modifier le texte. Pour valider, vous pouvez faire `ctrl`+`Enter` ou cliquer à l'extérieur de la zone de texte.

### Connecter des conteneurs
Pour connecter des conteneurs entre eux, cliquez sur la prise de sortie (à droite), puis sans relacher la souris, allez jusqu'à une prise d'entrée et relâchez la souris.

Si vous relâchez la souris sans vous trouver sur une prise d'entrée, un nouveau conteneur est créé, déjà connecté au précédent.

Pour supprimer un connecteur il suffit de double cliquer dessus.

### zoom/déplacement
Le déplacement dans l'éditeur se fait comme dans une Google Map: glisser/deposer pour déplacer et scroll pour zoomer.

### sélectionner des blocs
Un simple clic sur un bloc permet de le sélectionner. Pour ajouter un autre bloc à la sélection, maintenez la touche `Majuscule` enfoncée et cliquez sur un autre bloc.

Il est aussi possible de sélectionner plusieurs blocs d'un coup en dessinant une zone: maintenez `Majuscule` enfoncée puis dessinez une zone avec un glisser/déposer.

### copier/coller
Une fois un ou plusieurs blocs sélectionnés, il est possible de les copier avec `ctrl`+`C`, puis de les coller avec `ctrl`+`V`.


## Accords entre conteneurs

En français il est rapidement nécessaire de pouvoir accorder des éléments de phrase entre eux. Par exemple la générateur suivant peut produire des phrases incorrectes:

<p><img width="832" alt="Capture d’écran 2019-10-19 à 23 50 07" src="https://user-images.githubusercontent.com/1191418/67151791-32701580-f2cb-11e9-8092-da1eae917680.png"></p>

> J'ai une chiens

> J'ai deux balle

L'automotron permet d'indiquer les conteneurs à accorder entre eux en genre et en nombre, mais il faut d'abord indiquer l'accord de chaque mot. 

Le mot "chien" est **m**asculin **s**ingulier, noté `(ms)`. Il se note comme ceci: `chien(ms)`. Appliqué cet exemple cela donne:

```
balle(fs)
chiens(mp)
éléphant(ms)
```
Certains mots ne possèdent pas un accord précis en genre ou en nombre, comme "deux" ou "trois" - ils s'écrivent de la même manière au masculin ou féminin. Au lieu de les marquer `m` ou `f` ont peut utiliser `*`:

```
une(fs)
deux(*p)
trois(*p)
```

`(*p)` signifie "n'importe quel genre, pluriel".

Les conteneurs doivent maintenant être connectés entre eux via les prises d'accord:

<p><img width="797" alt="Capture d’écran 2019-10-19 à 23 59 54" src="https://user-images.githubusercontent.com/1191418/67151874-91825a00-f2cc-11e9-8eee-8782641450ec.png"></p>

La connection est faite à partir conteneur qui doit s'accorder (à droite) avec l'autre (à gauche). Elle signifie "s'accorde avec". 

L'automotron va faire ses choix dans l'ordre de la phrase: 

1. choisir entre "une", "deux" ou "trois" - dans ce cas-ci le conteneur ne s'accord avec aucun autre, le choix est donc totalement libre. Par exemple le hasard tombe sur "une";
2. choisir entre "balle", "chiens" ou "éléphant" - dans ce cas-ci le conteneur s'accorde avec un autre. Puisque le conteneur connecté via la prise d'accord contient "une" (féminin singulier), alors les choix possibles ne sont plus que "balle". 

Notons que dans cet exemple il est désormais impossible que le mot "éléphant" soit sélectionné, puisque le conteneur avec lequel il s'accorde ne contiendra jamais un mot marqué `(ms)`. On peut donc l'ajouter:

<p><img width="778" alt="Capture d’écran 2019-10-20 à 00 10 09" src="https://user-images.githubusercontent.com/1191418/67151934-fee2ba80-f2cd-11e9-973a-ff7bd98fc6e1.png"></p>

#### Notation des accords

La notation la plus simple est celle expliquée plus haut: à la suite du mot se trouve 2 lettres entre parenthèse qui qualifient le genre et le nombre, dans cet ordre: 

- La première lettre est soit un `m` (masculin) ou un `f` (féminin). 
- La deuxième est soit un `s` (singulier) ou un `p` (pluriel).

Exemples: `chien(ms)` - `montres(fp)`

Si le mot s'écrit de la même manière au masculin/féminin ou au singulier/pluriel, un `*` peut être utilisé:

Exemples: `deux(*p)` - `quelques(*p)` - `repas(m*)`

Une autre notation est possible pour donner plusieurs possibilités d'un seul coup, par exemple "chien" et "chienne"

`[chien, chienne](s)`

La parenthèse décrit cette fois 2 mots, l'un au masculin l'autre au pluriel, il n'est donc pas nécessaire de préciser le genre, seulement le nombre. 

Dans cette notation, le premier mot est toujours au masculin, le deuxième au féminin. Il est aussi possible de donner le singulier et le pluriel d'un coup:

`[chien, chiens](m)`

Puisque cette fois ci les deux mots sont au singulier et pluriel, il n'est nécessaire de renseigner que le genre entre parenthèse. Dans cette notation, le premier mot est toujours au singulier, le deuxième au pluriel.

Il est aussi possible de donner les 4 versions d'un coup:

`[chien, chienne, chiens, chiennes]`

L'ordre est alors: masculin singulier, féminin singulier, masculin pluriel, féminin pluriel.

Toutes ces notations peuvent être utilisées simultanément.

Exemple:

<p><img width="798" alt="Capture d’écran 2019-10-20 à 00 26 35" src="https://user-images.githubusercontent.com/1191418/67152082-4e29ea80-f2d0-11e9-8f5f-e7e0b26e974a.png"></p>

Il est aussi possible d'utiliser les accords sans générateur, directement avec un conteneur:

<p><img width="834" alt="Screenshot 2019-10-24 at 09 00 26" src="https://user-images.githubusercontent.com/1191418/67461051-be23d200-f63c-11e9-9d67-e87cf3b01da1.png"></p>

## Détail des blocs

Voir la page [Détail des blocs](blocs).






