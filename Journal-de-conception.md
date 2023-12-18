Cette page recense et explique les différents changement dans notre projet et les problèmes rencontrés.

## Evolution du concept d'application

La plupart des modifications subies par notre application n'est pas dues à des réflexions sur les persona mais à un manque de temps.
Etant nous même la cible type de notre application, il était plus facile pour nous de réfléchir en amont des fonctionnalités à implémenter.

### Passage de XML à Jetpack Compose 
Cette première modification n'est pas tout à fait une modification de fonctionnalités, mais une modification dans la manière de développer. En effet, sous les conseil de notre professeur, nous avons décidé d'arrêter d'utiliser les fichiers XML pour créer notre application et de passer à Jetpack Compose. Le développement n'étant pas très avancé, nous avons pu facilement effectuer cette migration.

Voici un exemple de composant créé avec XML: 

<img width="176" alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/9d79038a-5e06-46ee-98ef-ca2f02d368b6">

### Abandon de la barre de recherche
A l'origine, nous voulions implémenter une barre de recherche dans les pages "Carte" et "Evènements" pour permettre aux utilisateurs de chercher des évènements ou établissement par leur nom. Cependant, nous avons un temps limité de développement devant nous. Celle-ci n'étant pas une fonctionnalité clé de notre application, nous avons préféré nous concentrer sur d'autres fonctionnalités. <br>
Néanmoins, il est évident que nos utilisateurs trouveraient un avantage à avoir cette barre de recherche dans le futur. Si nous décidons de continuer le développement de notre application après la fin du trimestre, c'est une fonctionnalité que nous ajouterons très probablement.

**Design prévu :** <br>
![wireframe_bdr](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/6fd5ab1f-4ecf-4467-8f05-20b8ed2c7691)
 
**Design actuel :** <br>
<img alt="Capture d’écran 2023-11-19 à 09 59 59" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/675f8bdb-6e11-479e-9769-daabdbb9255c">


### Modification de la page "Carte"
Nous avons choisi de ne pas implémenter une carte avec des points de repère, mais une liste d'établissements, à la manière de "Too good to go" qui propose une vue avec des "cartes" par établissement. Nous avons fait ce choix car nos cibles ne connaissent, pour la plupart, pas Chicoutimi, et par conséquent, n'auront pas vraiment de point de repère sur une carte. <br>
Une liste étant généralement plus lisible et plus facile à parcourir que de nombreux points dispersés sur une carte, il nous semblait essentiel de préférer ce type d'affichage. C'est aussi quelque chose qui offre une meilleure accessibilité. <br>
Il est cependant évident que nos utilisateurs apprécieraient aussi avoir accès à une carte afin de ne pas avoir a changer d'application lorsqu'ils souhaitent savoir où se situe l'établissement. C'est pourquoi nous pensons tout de même ajouter une vue "Carte" plus tard.

**Design prévu :**<br>
<img width="176" alt="wireframe_map" src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/bf986ac9-4ac8-4a1d-80e0-7ce7c10fca6c">

**Design actuel :** <br>
<img width="176" alt="Capture d’écran 2023-11-19 à 10 00 06" src="https://github.com/ValentineGilles/SagLifeApp/assets/107481733/3fcd4b71-18df-49c2-9380-03d69342e34c">


### Abandon de la possibilité d'ajouter un événement/établissement en favori

Dans la première version de l'application, il ne sera pas possible d'ajouter un événement ou un établissement en favori comme il était prévu initialement. Encore une fois, nous avons dû faire ce choix par manque de temps. Le plus important pour nos utilisateurs est de se rensigner sur l'existence d'événements et d'établissement. L'ajout en favoris est une fonctionnalité de confort, permettant de retrouver les informations rapidement, mais aussi informer les organisateurs de combien de personnes participent à leur évènement. C'est pourquoi nous pensons tout de même rajouter cette fonctionnalité dans le futur.

**Design prévu :** <br>
![wireframe_events](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/7ae0573a-7180-46c6-b70e-b1fb32eec3a2)

**Design actuel :** <br>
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

Les utilisateurs reçoivent une notification à l'ajout d'un post, d'un événement, d'un établissement.


## Test d’utilisabilité

Le 20 Novembre 2023, nous avons fait tester le prototype de notre application à 5 personnes. Bien que nous n'ayons pas fini le développement de plusieurs fonctionnalités et connaissance de plusieurs bug, il était interessant d'avoir le retour de personnes extérieures au projet et cible de notre application.
Nous avons préparé en amont des questionnaires SEQ et SUS.

### Tâche 1 : S'inscrire et se connecter

**Moyenne de 4.6/5** <br>
**Temps de réalisation moyen : 68 sec** <br>
**Nombre de clic : 8** <br>

**Deux problèmes ont été remontés :**
> * Si un espace se trouve à la fin de l'adresse mail au moment de la connexion, la connexion échoue (hors les téléphones mettent souvent un espace tout seul après .com)
> * Un utilisateur a eu un problème au niveau de son adresse e-mail qui commence par prenom.nom@... Après avoir mis le premier point, le téléphone met automatiquement un espace. 

Ces deux problèmes dépendent peut être uniquement de la configuration du téléphone mais nous allons tout de même vérifier s'il est possible de les prévenir pour que l'utilisateur gagne en confort.

**Voici les suggestions qui ont été faites :**
> * **Mettre un champs mail à la place du champs texte :** Nous devons vérifier si cela existe.
> * **Rendre le bouton de déconnexion plus visible :** Il n'est actuellement pas à l'emplacement prévu, puisque nous n'avons pas encore eu le temps de créer la page de profil..
> *  **Aller au prochain champs quand on appuie sur entrée :** C'est une bonne idée que nous allons étudier
> * **Se connecter directement après l'inscription :** Actuellement il n'est pas nécessaire de confirmer son adresse e-mail pour se connecter sur l'application, donc la suggestion est cohérente, mais pour une meilleure modération, il est évident que nous la ferons valider plus tard. Donc nous ne prendrons pas cette suggestion en compte.

### Tâche 2 : Créer et modifier un post

**Moyenne de 4.6/5** <br>
**Temps de réalisation moyen : 35 sec** <br>
**Nombre de clic : 6** <br>

**Un problème a été remonté :**
> * Le tag de catégorie assigné au post disparait à la modification

**Voici les suggestions qui ont été faites :**
> * Il n'est pas évident de devoir ajouter un tag. Il faudrait en sélectionner un par défaut. : Il est important que les posts soient rangé dans des catégories cohérentes. Les mettre dans un "fourre-tout" par défaut ferait perdre toute l'utilité des filtres.
> * Ajouter la possibilité de mettre plusieurs tags : L'option est à réfléchir si les utilisateurs en voit l'utilité dans des conditions réelles.


### Tâche 3 : Commenter un post de la catégorie "Magasin" et modification de son commentaire

**Moyenne : 5/5** <br>
**Temps de réalisation moyen : 30 sec** <br>
**Nombre de clic : 6** <br>


**Deux problèmes ont été remontés :**
> * Un utilisateur n'a pas vu les filtres de post : Peut-être faudrait il mieux les mettre en avant en changeant leur couleur par défaut.
> * Bug : Un commentaire a été publié en triple sans nom de l'auteur. Nous n'avons pas réussi à le reproduire : A surveiller donc.

**Voici les suggestions qui ont été faites :**
> * Bloquer commentaires vides** : Evidemment, c'est mieux !
> * Ajouter un bouton "j'aime"** : C'est prévu mais pas dans la version alpha. C'est une fonctionnalité de confort.
> * Modifier l'ordre de tri des commentaires** : Même chose.

### Tâche 4 : Créer un évènement et afficher ses informations

**Moyenne : 4.2/5** <br>
**Temps de réalisation moyen : 1 min** <br> 
**Nombre de clic : 10**

**Un problème a été remonté :**
> * **Les champs s'effacent quand l'image a été sélectionnée** : Problème à étudier
> * **Ajouter un tri par date** : Prévu !

**Voici les suggestions qui ont été faites :**
> * **Mettre un aperçu de l'image** 
> * **Mettre deux chiffres pour les horaires (16:00 au lieu de 16:0)**
> * **Mettre le texte sur le bouton de sélection d'image en Français**
> * **Si possibilité de ne pas mettre d'image alors mettre une image par défaut en fonction du tag**
> * ** Afficher un message d'erreur pour savoir ce qui empêche l'enregistrement **
> * **Problème avec l'heure de fin qui n'est pas logique** : A étudier

### Tâche 5 : Afficher un établissement de l'onglet "Carte" et lire les informations

**Moyenne : 5/5** <br>
**Temps de réalisation moyen : 15 sec** <br>
**Nombre de clic : 4** <br>

Pas de problème remonté. <br>
Pas de suggestion.


### Autres suggestions :
* Mettre un indicateur de couleur pour savoir sur quel onglet on se situe sur la barre de navigation.


### SUS

* Je voudrais utiliser ce système fréquemment : 4.2/5
* Ce système est inutilement complexe : 1/5
* Ce système est facile à utiliser : 4.8/5
* J’aurais besoin du soutien d’un technicien pour être capable d’utiliser ce système : 1/5
* Les différentes fonctionnalités de ce système sont bien intégrées : 4.8/5
* Il y a trop d’incohérences dans ce système : 1.6/5
* La plupart des gens apprendront à utiliser ce système très rapidement : 4.8/5
* Ce système est très lourd à utiliser : 1.2/5
* Je me suis senti très en confiance en utilisant ce système : 4.6/5
* J’ai eu besoin d’apprendre beaucoup de choses avant de pouvoir utiliser ce système : 1.2/5

![image](https://github.com/ValentineGilles/SagLifeApp/assets/71833334/30649b5e-3486-4978-9989-6b44e17e6baf) <br>
**Score total :** 95.5

Ce qui fait de notre application une application avec du potentiel !

## Correction des problèmes remontés

> * Si un espace se trouve à la fin de l'adresse mail au moment de la connexion, la connexion échoue (hors les téléphones mettent souvent un espace tout seul après .com)

✔️ Nous avons corrigé le problème en utilisant la fonction trim(), qui supprime les espaces en début et en fin d'adresse e-mail : </br>
`val trim_email = email.trim()`

> * Un utilisateur a eu un problème au niveau de son adresse e-mail qui commence par prenom.nom@... Après avoir mis le premier point, le téléphone met automatiquement un espace.

❌ Ce problème provenant de la configuration du téléphone, c'est à l'utilisateur de désactiver le correcteur automatique.

> * Le tag de catégorie assigné au post disparait à la modification

✔️ Le code a été modifié pour afficher le tag récupéré depuis Firebase. L'implémentation était en cours mais pas encore terminée. <br>
<img src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/e0602be3-83a8-4ead-994f-f6956971bee8" width="250">


> * Un utilisateur n'a pas vu les filtres de post

✔️ Modification des couleurs pour faire ressortir les filtres. Difficile de faire mieux car les filtres sont quand même plutôt visibles de base.

**Avant :** <br>
<img src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/15383327-b52a-463e-b1f7-af9abf230b9a" width="250">
<img src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/0dca6644-2e76-43d4-9676-d9dfa3fdbfd0" width="250">

**Après :** <br>
<img src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/76c241e1-caed-4abf-8898-2acbe046413b" width="250">
<img src="https://github.com/ValentineGilles/SagLifeApp/assets/71833334/71c6428b-ab36-468c-b391-2245f57df12f" width="250">

> * Bug : Un commentaire a été publié en triple sans nom de l'auteur. Nous n'avons pas réussi à le reproduire : A surveiller donc.

❌ Le bug n'ayant pas pu être reproduit, nous n'avons pas pu résoudre ce problème. Peut-être étais-ce une simple désynchronisation avec le serveur de Firebase ?

> * Les champs s'effacent quand l'image a été sélectionnée

✔️ Le problème a été résolu tout seul lorsque nous avons fait des modifications pour télécharger et afficher l'image après séléction.


## Liste des suggestions mises en place : 
> * Ajouter un tri par date pour les événements
> * Rendre le bouton de déconnexion plus visible : En cours de déplacement dans la page de profil
> * Aller au prochain champs quand on appuie sur entrée 
> * Bloquer commentaires vides
> * Ajouter un bouton "j'aime"
> * Modifier l'ordre de tri des commentaires
> * Mettre un aperçu de l'image ✔️
> * Mettre deux chiffres pour les horaires (16:00 au lieu de 16:0)
> * Mettre le texte sur le bouton de sélection d'image en Français ✔️
> * Si possibilité de ne pas mettre d'image alors mettre une image par défaut en fonction du tag
> * Afficher un message d'erreur pour savoir ce qui empêche l'enregistrement
> * Problème avec l'heure de fin qui n'est pas logique**
> * Mettre un indicateur de couleur pour savoir sur quel onglet on se situe sur la barre de navigation.
