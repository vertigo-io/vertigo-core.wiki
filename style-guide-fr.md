#Objectifs 

Construire un système robuste mais souple, performant... n'est pas une tache aisée à en juger par la qualité moyenne des projets informatiques.
Vertigo est basé sur quelques principes de développement. 

#Principes
- Partout chercher la solution la plus simple
- Proposer une api concise aux développeurs 
- Favoriser un découplage par modules puis par composants
- Favoriser la programmation défensive
- Favoriser la programmation par contrat
- Isoler les dépendances externes dans des composants appelés "plugins"
- Préférer la délégation et la composition à l'héritage
- Eviter les objets "null"
- Favoriser les objets immuables

Et de manière plus opérationnelle...
- Faire des choix afin de proposer le minimum de méthodes publiques (api simple & concise) 
- Utiliser des interfaces (programmation par copntrat)
- Utiliser les assertions (programmation défensive)
- Utiliser les options (objets null)
- Utiliser les builders (objets immuables)

## Option
Une liste est vide jamais null
Dans une api, sauf à être bien documentée, un objet, en entrée ou en sortie n'est jamais null, il est éventuellement optionnel et dans ce cas on utilisera les options.
Exemple :
	Option<String> getName();

Cette méthode définit ainsi de manière non ambigüe que la propriété "name" est optionnelle.
 
## Assertion

## Builder
