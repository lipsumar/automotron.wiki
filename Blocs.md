# Détails des blocs

* [Conteneur](#conteneur)
* [Générateurs](#générateurs)
  * [list](#générateur-list)
  * [macro](#générateur-macro)
  * [proxy](#générateur-proxy)
  * [external graph](#générateur-external-graph)
  * [dynamic list](#générateur-dynamic-list)
  * [number generator](#générateur-number-generator)
* [Opérateurs](#opérateurs)
  * [split](#opérateur-split)
  * [loop](#opérateur-loop)
  * [tag](#les-opérateur-tag-et-logic)
  * [logic](#les-opérateur-tag-et-logic)

## Conteneur

<p><img width="750" alt="Capture d’écran 2019-10-20 à 00 37 29" src="https://user-images.githubusercontent.com/1191418/67152200-d6f55600-f2d1-11e9-8960-d93f0003b6b6.png"></p>

Un conteneur permet d'ajouter des mots ou des textes les uns à la suite des autres. C'est les conteneurs qui définissent l'ordre des mots dans la phrase.

Un conteneur peut soit contenir un mot, soit être connecté à un générateur - le mot sera alors choisi par le générateur.

## Générateurs 

Les générateurs permettent d'alimenter des conteneur. Lorsqu'un conteneur connecté à un générateur doit donner une valeur, le générateur est appelé et renvoie une valeur (en choisissant dans une liste par exemple). Cette valeur peut être toujours la même ou différente en fonction du générateur.

Il est possible de connecter un générateur à un ou plusieurs conteneurs:

<p><img width="941" alt="Capture d’écran 2019-10-20 à 00 40 42" src="https://user-images.githubusercontent.com/1191418/67152249-7286c680-f2d2-11e9-95ab-0e97a534faa6.png"></p>


### Générateur "list"

<p><img width="804" alt="Capture d’écran 2019-10-20 à 00 38 46" src="https://user-images.githubusercontent.com/1191418/67152214-01dfaa00-f2d2-11e9-89fd-c3abfdffe6ed.png"></p>

Un générateur "list" contient plusieurs mots (un par ligne) et permet d'alimenter un conteneur. Lorsque qu'il doit renvoyer une valeur à un conteneur, il choisit un mot au hasard dans la liste (en respectant les règles d'accord du conteneur).

Il est possible que ce générateur renvoie la même valeur deux fois de suite, surtout lorsque la liste est courte.

### Générateur "macro"
<p><img width="1033" alt="Capture d’écran 2019-10-20 à 00 49 54" src="https://user-images.githubusercontent.com/1191418/67152309-8c74d900-f2d3-11e9-8f30-e79f60bb57bd.png"></p>

Une macro permet de réutiliser un ensemble de conteneurs plusieurs fois dans la même phrase. Lorsqu'une macro doit renvoyer une valeur, elle exécute les conteneurs qui sont connectés à sa droite. Le résultat sera différent à chaque fois si les conteneurs connectés le permettent.

### Générateur "proxy"
<p><img width="1115" alt="Capture d’écran 2019-10-20 à 21 39 05" src="https://user-images.githubusercontent.com/1191418/67165166-111e3080-f382-11e9-82ec-4e147939633e.png"></p>

Un proxy fonctionne comme une [macro](#générateur-macro) mais il n'exécutera les conteneurs qu'une seule fois puis renverra toujours la même chose. L'exemple ci-dessus renverra par exemple:

> Un superbe tigre et un superbe tigre

> Un beau chien et un beau chien

> Un grand chat et un grand chat

### Générateur "external graph"
<p><img width="796" alt="Capture d’écran 2019-10-31 à 23 09 15" src="https://user-images.githubusercontent.com/1191418/67989556-7bad5700-fc33-11e9-9411-fca5639bfb41.png">
</p>

Le genérateur "external graph" permet d'inclure un autre graph en utilisant son id (disponible dans l'URL de l'éditeur)

C'est le même effet qu'une macro, mais pour un graph entier. 

Attention, les accords ne seront pas respectés.

### Générateur "dynamic list"
<p><img width="1084" alt="Capture d’écran 2019-11-04 à 22 37 03" src="https://user-images.githubusercontent.com/1191418/68160259-a6f5b600-ff53-11e9-8617-3331e355c6ee.png"></p>

Un générateur "dynamic list" se comporte comme un générateur "list", si ce n'est que son contenu n'est pas fixe. Son contenu est alimenté par d'autres conteneurs.

Lorsqu'un conteneur est connecté par le dessus d'une "dynamic list", il ajoutera une valeur dans celle ci à chaque fois qu'il sera évalué.

L'exemple ci-dessus donne par exemple:

> Soit marc ou jules -> jules


### Générateur "number generator"
<p><img width="876" alt="Capture d’écran 2019-11-04 à 22 25 48" src="https://user-images.githubusercontent.com/1191418/68159442-12d71f00-ff52-11e9-99c3-fc467bff4d0f.png"></p>

Le "number generator" permet d'obtenir des nombres. Par défaut ce générateur renverra le nombre suivant à chaque fois qu'il est appelé.

L'exemple ci-dessus produira:

> Liste 1 ... 2 ... 3 ... 4 ... Fin

Il peut aussi produire une valeur aléatoire. Pour cela il suffit de l'éditer et donner la valeur `random(1, 10)` pour générer des nombres entre 1 et 10 par exemple.



## Opérateurs

Les opérateurs ne génère pas de texte, mais permettent de contrôler la manière dont les blocs se suivent. 

### Opérateur "split"
Lorsque plusieurs conteneurs sont connectés à la suite d'un autre, comme ceci:

<p><img width="788" alt="Capture d’écran 2019-10-20 à 21 47 04" src="https://user-images.githubusercontent.com/1191418/67165245-2c3d7000-f383-11e9-9326-74fee7e24b9c.png"></p>

alors le choix de la route à prendre est aléatoire: il y a autant de chance que ce soit l'une ou l'autre. 

L'opérateur "split" peut aussi être utilisé et aura le même résultat:

<p><img width="811" alt="Capture d’écran 2019-10-20 à 21 49 54" src="https://user-images.githubusercontent.com/1191418/67165276-92c28e00-f383-11e9-8fa1-9632c1856446.png"></p>

En revanche, il est possible de modifier le pourcentage de chance de choisir l'une ou l'autre route. Ici la route du haut a plus de chance d'être choisie:

<p><img width="789" alt="Capture d’écran 2019-10-20 à 21 52 30" src="https://user-images.githubusercontent.com/1191418/67165321-ef25ad80-f383-11e9-94a3-d9f5fdefb1c1.png"></p>


### Opérateur "loop"
L'operateur loop permet de répéter une suite de conteneurs un certain nombre de fois:

<p><img width="989" alt="Capture d’écran 2019-10-20 à 22 01 52" src="https://user-images.githubusercontent.com/1191418/67165451-44ae8a00-f385-11e9-83ce-f0b3acfcc07e.png"></p>

> J'ai acheté du beurre hors tva , du jambon à moitié prix , des crèpes à moitié prix , du jambon en plastique , et c'est tout

### Les opérateur "tag" et "logic"

Ces blocs sont expérimentaux et permettent de passer par javascript pour plus de contrôle. 

Un tag ne produit aucun texte, il sert simplement à ajouter une information dans la séquence produite par l'automotron. Les tags peuvent ensuite être lus par un opérateur "logic":

<p><img width="1114" alt="Capture d’écran 2019-10-20 à 22 06 31" src="https://user-images.githubusercontent.com/1191418/67165490-e9c96280-f385-11e9-9c3f-9f67a2a788a3.png"></p>

Le code de l'opérateur "logic" est le corps d'une fonction javascript. Cette fonction doit retourner une String. Cette String doit correspondre à un tag suivant directement le bloc "logic". Le chemin de ce tag sera alors choisi pour poursuivre le texte.

La seule fonction disponible pour l'instant permet de lire le dernier tag ajouté à la séquence: `lastTag()`


