# Bienvenue sur le wiki du projet Eureka

## Objectif du projet

Faciliter la recherche de références sur étagères en mettant en avant les casiers contenant les références recherchées.

## Description

Un élément composé de composants doit être assemblé par un opérateur.

L'opérateur doit identifier les références des composants disposés dans un rayonnage.

Chaque composant est identifié par un code. Les différents composés sont également identifiés par des codes.

Il existe une liste des composants nécessaires à chaque composé.

Dans les mêmes rayonnages, plusieurs opérateurs peuvent rechercher des composants différents ou similaires pour assembler des composés différents. Il est donc nécessaire de différencier les composants trouvés pour chaque opérateur.

La fréquence de changement de référence de composant à un emplacement est faible (<=1/an).

Les casiers contenant les composants sont de la même dimension.

![Cas d'utilisation](./Image/eureka.png)

## Architecture matérielle

* [Araignée de câblage](../blob/master/DOC/EUREKA%20ARAIGNEE%20DE%20CABLAGE.docx)

![Schéma d'architecture matérielle](./Image/materiel.svg)

### Exemple d'installation à deux rayonnages

![Exemple d'installation à deux rayonnages](./Image/installation.svg)

## Architecture logicielle

* [Liste des topics MQTT](./topics)
* [Rayonnage](./archi-logicielle-rayonnage)

## Environnement

[Jupyter Notebook](./jupyter-notebook)
