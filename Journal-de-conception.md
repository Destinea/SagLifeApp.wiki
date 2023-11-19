Cette page recense et explique les différents changement dans notre projet et les problèmes rencontrés.

## Evolution du concept d'application

### Passage de XML à Jetpack Compose 
Nous avons décidé d'arrêter d'utiliser XML et de passer à jetpack compose pour le design de notre application. Le développement n'étant pas très avancé, nous avons pu facilement effectuer cette migration.

Voici un exemple de composant créé avec XML: 
![image](https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9d79038a-5e06-46ee-98ef-ca2f02d368b6)

### Abandon de la bar de recherche
Nous avons choisi de ne plus implémenter la barre de recherche. Celle-ci n'étant pas une fonctionnalité clé de notre application. De plus, nous n'avons pas le temps de l'implémenter. Une possibilité d'implémentation dans le futur serait, de créer une fonction qui prend en entrer un texte et qui parcours la liste des événements par exemple. La fonction regarderait s'il y a une correspondance du texte avec le titre ou la description et retournerait une liste d'événements correspondants.  

### Modification de la page "Map"
Nous avons revu la partie map de notre application. Et avons choisi de ne pas implémenter une carte avec des points de repère. Mais une liste d'établissements. Nous nous sommes inspiré de l'application too good to go qui propose à la fois la vue avec des cards et une autre avec des points sur une carte. Par la suite, la map pourra être implémenté dans l'application en plus de la liste des événements.

### Abandon de la possibilité d'ajouter un événement/établissement en favori
Dans la première version de l'application, il ne serra pas possible d'ajouter un événement ou un établissement en favori comme il était prévu initialement. Cella ne gêne en rien les fonctionnalités clé pour l'utilisateur. Et ses fonctionnalités pourront être rajouté par la suite avec un peu plus de temps.

En conclusion, nous avons choisi de nous concentrer sur les fonctionnalités clé de notre application afin de proposer une première version finie et de qualité.

## Fonctionnalités implémentées

* Accueil:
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
