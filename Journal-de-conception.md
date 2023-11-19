````Cette page recense et explique les différents changement dans notre projet et les problèmes rencontrés.

## Evolution du concept d'application

### Passage de XML à Jetpack Compose 
Sous les conseil de notre professeur, nous avons décidé d'arrêter d'utiliser XML et de passer à Jetpack compose pour le design de notre application. Le développement n'étant pas très avancé, nous avons pu facilement effectuer cette migration.

Voici un exemple de composant créé avec XML: 

<img width="176" alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9d79038a-5e06-46ee-98ef-ca2f02d368b6">

### Abandon de la bar de recherche
Nous avons choisi de ne plus implémenter la barre de recherche. Celle-ci n'étant pas une fonctionnalité clé de notre application, nous avons préféré se concentrer sur d'autres fonctionnalités. Cependant, il est évident que nos utilisateurs trouveraient un avantage à avoir cette barre de recherche dans le futur. Une possibilité d'implémentation serait, de créer une fonction qui prend en entrer un texte et qui parcours la liste des événements par exemple. La fonction regarderait s'il y a une correspondance du texte avec le titre ou la description et retournerait une liste d'événements correspondants.

Avant :
![wireframe_bdr](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/6fd5ab1f-4ecf-4467-8f05-20b8ed2c7691)
 
Après :
<img width="176" alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/675f8bdb-6e11-479e-9769-daabdbb9255c">


### Modification de la page "Map"
Nous avons revu la partie map de notre application. Et avons choisi de ne pas implémenter une carte avec des points de repère. Mais une liste d'établissements. Nous nous sommes inspiré de l'application too good to go qui propose à la fois la vue avec des cards et une autre avec des points sur une carte. Par la suite, la map pourra être implémenté dans l'application en plus de la liste des événements.
Encore une fois, ce n'est pas une question de préférence pour nos personas mais une question de temps. Il est évident que nos utilisateurs pourraient préférés visualiser où se situe les lieux sur une carte.

Avant :
<img width="176" alt="wireframe_map" src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/bf986ac9-4ac8-4a1d-80e0-7ce7c10fca6c">

Après : 
<img width="176" alt="Capture d’écran 2023-11-19 à 10 00 06" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/3fcd4b71-18df-49c2-9380-03d69342e34c">


### Abandon de la possibilité d'ajouter un événement/établissement en favori
Dans la première version de l'application, il ne sera pas possible d'ajouter un événement ou un établissement en favori comme il était prévu initialement. Cela ne gêne en rien les fonctionnalités clés pour l'utilisateur. En effet, l'utilisateur pourra tout de même être tenu au courant des événements à venir. Ces fonctionnalités pourront être rajouté par la suite avec un peu plus de temps. 

Avant :
![wireframe_events](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/7ae0573a-7180-46c6-b70e-b1fb32eec3a2)
 


Après : 

<img width="170" alt="Capture d’écran 2023-11-19 à 09 57 58" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9c2dcb17-f3c1-4422-acfd-173d15711725">



En conclusion, nous avons choisi de nous concentrer sur les fonctionnalités clé de notre application afin de proposer une première version finie et de qualité.

## Fonctionnalités implémentées

* Accueil:
    * Afficher les 3 derniers posts
* Evénement:
    * Explorer rapidement les événements
    * Avoir plus d'information sur un événement
    * Ajouter un événement
* Carte:
    * Explorer rapidement les établissements
    * Avoir plus d'information sur un établissement
    * Ajouter un établissement
* Forum:

### Spécificités
Pour la navigation, nous avons utilisé le composant NavHost avec des fragments.

Pour la base de données, nous avons utilisé firebase.
