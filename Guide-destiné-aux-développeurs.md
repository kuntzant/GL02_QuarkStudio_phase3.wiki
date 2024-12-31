# Guide destiné aux développeurs

Bienvenue dans le guide destiné aux développeurs pour l'évolution et la maintenance de ce logiciel.

## Tables de matières
1. [Organisation Générale](#organisation-générale)
2. [Organisation des fichiers fonctionnalités](#organisation-des-fichiers-fonctionnalités)

## Organisation Générale
Ce logiciel s'organise en différents dossiers contenant chacun un type de fichiers en particulier.

Le dossier "data" contient l'entièreté des fichiers de données d'emploi du temps au format .cru utilisés par l'application.

Le dossier "node_modules" contient les fichiers nécessaires aux modules Node.js utilisés par l'application.

Le dossier "output" est le dossier où les fichiers générés par l'application sont créés.

Le dossier "pdf" contient le cahier des charges et le sujet original du projet.

Le dossier "spec" contient les fichiers de tests unitaires du logiciel.

Le dossier "src" est séparé en deux catégories:
*    le dossier "logic" qui contient les fichiers nécessaires au fonctionnement interne de l'application
*    les fichiers hors du dossier "logic" qui traitent l'affichage produit par l'application dans le terminal ainsi que le parseur de données;
 
## Organisation des fichiers fonctionnalités
Dans les dossiers "spec", "src" et "src/logic" se trouvent des fichiers au nom semblable chacun lié à une des fonctionnalités de l'application.

Le nom de chacun de ces fichiers indique quelle fonctionnalité de l'application y fait appel et son rôle pour celle-ci. 

Les noms de base de ces fichiers sont:
* ICalExport
* roomAvailability
* roomCapacity
* roomOccupancyRate
* roomSearch
* roomTimeAvailability
* scheduleConflictCheck
  
