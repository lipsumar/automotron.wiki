# Détails des blocs

* [Conteneur](#conteneur)
* [Générateurs](#générateurs)
  * [list](#générateur-list)
  * [macro](#générateur-macro)
  * [proxy](#générateur-proxy)
* [Opérateurs](#opérateurs)
  * [split](#opérateur-split)
  * [loop](#opérateur-loop)
  * [tag](#opérateur-tag)
  * [logic](#opérateur-logic)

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

### Opérateur "split"
todo

### Opérateur "loop"
todo

### Opérateur "tag"
todo

### Opérateur "logic"
todo