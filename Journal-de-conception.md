Cette page recense et explique les différents changement dans notre projet et les problèmes rencontrés.

## Evolution du concept d'application

La plupart des modifications subies par notre application n'est pas dues à des réflexions sur les persona mais à un manque de temps.
Etant nous même la cible type de notre application, il était plus facile pour nous de réfléchir en amont des fonctionnalités à implémenter.

### Passage de XML à Jetpack Compose 
Cette première modification n'est pas tout à fait une modification de fonctionnalités, mais une modification dans la manière de développer. En effet, sous les conseil de notre professeur, nous avons décidé d'arrêter d'utiliser les fichiers XML pour créer notre application et de passer à Jetpack Compose. Le développement n'étant pas très avancé, nous avons pu facilement effectuer cette migration.

Voici un exemple de composant créé avec XML: 

<img width="176" alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9d79038a-5e06-46ee-98ef-ca2f02d368b6">

### Abandon de la barre de recherche
A l'origine, nous voulions implémenter une barre de recherche dans les pages "Carte" et "Evènements" pour permettre aux utilisateurs de chercher des évènements ou établissement par leur nom. Cependant, nous avons un temps limité de développement devant nous. Celle-ci n'étant pas une fonctionnalité clé de notre application, nous avons préféré nous concentrer sur d'autres fonctionnalités. 
Néanmoins, il est évident que nos utilisateurs trouveraient un avantage à avoir cette barre de recherche dans le futur. Si nous décidons de continuer le développement de notre application après la fin du trimestre, c'est une fonctionnalité que nous ajouterons très probablement.

Design prévu :
<br>
![wireframe_bdr](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/6fd5ab1f-4ecf-4467-8f05-20b8ed2c7691)
 
Design actuel : <br>
<img alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/675f8bdb-6e11-479e-9769-daabdbb9255c">


### Modification de la page "Carte"
Nous avons choisi de ne pas implémenter une carte avec des points de repère, mais une liste d'établissements, à la manière de "Too good to go" qui propose une vue avec des "cartes" par établissement. Nous avons fait ce choix car nos cibles ne connaissent, pour la plupart, pas Chicoutimi, et par conséquent, n'auront pas vraiment de point de repère sur une carte. 
Une liste étant généralement plus lisible et plus facile à parcourir que de nombreux points dispersés sur une carte, il nous semblait essentiel de préférer ce type d'affichage. C'est aussi quelque chose qui offre une meilleure accessibilité.
Il est cependant évident que nos utilisateurs apprécieraient aussi avoir accès à une carte afin de ne pas avoir a changer d'application lorsqu'ils souhaitent savoir où se situe l'établissement. C'est pourquoi nous pensons tout de même ajouter une vue "Carte" plus tard.

Design prévu :<br>
<img width="176" alt="wireframe_map" src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/bf986ac9-4ac8-4a1d-80e0-7ce7c10fca6c">

Design actuel : <br>
<img width="176" alt="Capture d’écran 2023-11-19 à 10 00 06" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/3fcd4b71-18df-49c2-9380-03d69342e34c">


### Abandon de la possibilité d'ajouter un événement/établissement en favori

Dans la première version de l'application, il ne sera pas possible d'ajouter un événement ou un établissement en favori comme il était prévu initialement. Encore une fois, nous avons dû faire ce choix par manque de temps. Le plus important pour nos utilisateurs est de se rensigner sur l'existence d'événements et d'établissement. L'ajout en favoris est une fonctionnalité de confort, permettant de retrouver les informations rapidement, mais aussi informer les organisateurs de combien de personnes participent à leur évènement. C'est pourquoi nous pensons tout de même rajouter cette fonctionnalité dans le futur.

Design prévu :<br>
![wireframe_events](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/7ae0573a-7180-46c6-b70e-b1fb32eec3a2)

Design actuel : <br>
<img alt="Capture d’écran 2023-11-19 à 09 57 58" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9c2dcb17-f3c1-4422-acfd-173d15711725">


En conclusion, nous avons choisi de nous concentrer sur les fonctionnalités clé de notre application afin de proposer une première version finie et de qualité. Elle pourra ensuite être améliorée avec les fonctionnalités de "confort" citées précédemment.

## Fonctionnalités

### Accueil
    * Affiche les 3 derniers posts
    * Affiche les 3 évenements à venir
    * Affiche 3 établissements au hasard
### Evénements
    * Explorer rapidement les événements
    * Avoir plus d'informations sur un événement
    * Ajouter un événement
### Carte
    * Explorer rapidement les établissements
    * Avoir plus d'information sur un établissement
    * Ajouter un établissement
### Forum
    * Ajouter un post
    * Modifier son propre post
    * Commenter un post
    * Modifier son commentaire
    * Filtrer les posts par catégorie

### Spécificités
Pour la navigation, nous avons utilisé le composant NavHost avec des fragments.

Pour la base de données, nous avons utilisé firebase.

## Test d’utilisabilité