# Welcome to the CommiCasa wiki!

## Compte possible déjà remplis

* Email : billy@test.ch
* MDP : secret

## Cahier des charges - Développement Web

### Etudiant : 	
* Dubois Jeremy, 
* Feuillade Julien,
* Srdjenovic Luca

### Professeur :
* Grunenwald David

### Assistant de cours :
* Steve Visinand

### Situation initiale

Lorsqu’on est amené à aller faire des commissions, on s’est tous demander ce qui était utile à racheter ou non en fonction de ce qu’il reste. De ce faite, nous avons décidé d’implémenter une application qui ferait l’inventaire des différents produits de la maison.
Afin que l’application soit utile en tout lieu, l’interface utilisateur doit être responsive afin de permettre une utilisation sur mobile. Le projet étant réalisé dans le cadre du cours « Développement Web », le framework Laravel sera utilisé.
Buts du projet
Le but du projet est de développer une application d’inventaire avec différentes fonctionnalités. Ces fonctionnalités sont décrites ci-dessous.

### Les fonctionnalités primordiales sont :
* Gestion de compte : un utilisateur représente un habitat avec sa propre liste de course, un habitat possède donc un stock, une liste de courses et une liste de recette personnalisable.
* Ajout et suppression d'un produit
* Affichage sous forme de liste du stock actuel de l'habitat :
   * Les informations affichées ; Une image, un nom, la quantité actuel, un bouton d'ajout à la liste des courses et des boutons de gestion de la quantité
* Code de couleur de la liste de stock en fonction de la quantité :
   * Jaune : la quantité est en dessous ou égale au seuil défini par l'utilisateur
   * Rouge : la quantité est à 0
* Page de création et d'édition de produit :  
   * L'idée de base est de spécifier la quantité du produit par unité afin de simplifier la gestion des différents types d'unités (Boîte de 6 oeufs, etc ....)
   * La quantité représente le nombre par unité dont la quantité est spécifié dans le nom (1 x 6 Oeufs)
   * Un seuil permet l’avertissement par un changement de couleur dans la liste du stocks lorsque ce dernier est descendu à une certaine limite
   * La catégorie est un outil de tris dans la liste du stock
   * La récurrence permet d'activer l'ajout automatique dans la liste des courses lorsque la quantité atteint le seuil ou 0
   * Description du produit ou toute autre informations utiles (provenance, etc ...)
   * Une image permettant une visualisation facile du produit
* Liste de courses : 
   * Affichage sous forme de liste de nos courses
   * Récupération automatique des produits demandés ou récurrents nécessaires
   * Par produit, la quantité a acheté est ajoutable soit par unité ou à travers une saisis de la quantité
   * Lorsque la quantité a été modifier, le ligne du produit passe en vert et ce retrouve en bas
* Les recettes : 
   * Ce sont des listes personnalisable par l'utilisateur qui permette d'ajouter un ou plusieurs produits à la liste de courses

### Les fonctionnalités optionnelles sont :
* Gestion d’image d’un produit : 
   * Gérer la possibilité d'ajouter une image depuis un smartphone
* Exporter sous format PDF la liste de courses ou une option d'impression


## Maquette

[Maquette](https://1drv.ms/b/s!AvoTJwx-SeBTxBvPxuu6vrBRhiiA)

## DataBase

[DataBase](https://1drv.ms/u/s!AvoTJwx-SeBTxEC3pA2fa3-fzvkG)
