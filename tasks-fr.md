# Gestion des taches dans Vertigo.

##Introduction
Une tache, au sens Vertigo, fait partie de la couche Intégration ou DAO (Data Access Object) et permet de faciliter les échanges avec n'importe quel système de stockage de données : 

- Base de données relationnelle, 
- LDAP, 
- Base de données non relationnelle, 
- Moteur d'indexation, 
- Web Services, 
- etc... 

Vertigo est fondé sur une approche déclarative, les taches Vertigo sont donc conçues pour centraliser la problématique d'accès aux données en un et seul endroit (Fichiers de paramétrage KSP). 
La déclaration des taches est une tache de conception. 

## Principes
Pour utiliser une tache Vertigo, il faut l'avoir préalablement paramétrée. 
Une tache Vertigo doit être vue comme une boîte noire réalisant une tache bien précise. 
Les taches Vertigo sont des taches techniques et non métier, ainsi ne faut-il pas les comparer avec les services métiers généralement évoqués dans des architectures SOA (Services Oriented Architecture). Comprendre une tache c'est comprendre son utilisation et son paramétrage. 

##Utilisation
Le fonctionnement d'une tache se passe en trois étapes 

- injection des données 
- Exécution de la tache 
- Récupération des données créées. 

Le fonctionnement est monitoré de façon automatisé. 

- Fonctionnement réussi ou non, 
- Temps de réponse 


Paramétrage
Le paramétrage est un travail de conception qui permet de préciser : 
- les données en entrée (nom, domain vertigo, caractère obligatoire) 
- les données en sortie (nom, domain vertigo, caractère obligatoire) 
- le moteur d'exécution utilisé : TaskEngine 
- le paramétrage du TaskEngine  
 
 
Concrètement si l'on désire effectuer une requête à la base de données (type de recherche de personne à partir d'un formulaire de recherche), on précise : 

- Le nom de la tache ex: TK_ LOAD_ XXXX 
- Le taskEngine à utiliser ex: TaskEngineSelect 
- Les paramètres en entrée ex: le critère de recherche nommé DTO_ CRITERE de type DT_ PERSONNE _ CRITERE 
- Les paramètres en sortie ex: la collection DTC_ RESULT de type DT_ PERSONNE 

