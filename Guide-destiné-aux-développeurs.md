# Guide destiné aux développeurs

Bienvenue dans le guide destiné aux développeurs pour l'évolution et la maintenance de ce logiciel.

## Tables de matières
1. [Organisation Générale](#organisation-générale)
2. [Organisation des fichiers fonctionnalités](#organisation-des-fichiers-fonctionnalités)
3. [Autres fichiers](#autres-fichiers)
4. [Modules](#modules)
5. [Cahier de recettes](#cahier-de-recettes)
6. [Pistes d'évolution](#pistes-d'évolution)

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
* roomSearch correspondant à la fonctionnalité 1 qui permet de savoir quelles salles sont associées à un cours 
* roomCapacity correspondant à la fonctionnalité 2 qui permet de savoir le nombres de places dans une salle
* roomAvailability correspondant à la fonctionnalité 3 qui permet de savoir quand une salle est disponible
* roomTimeAvailability correspondant à la fonctionnalité 4 qui permet de savoir quelle salles sont disponibles sur une plage de temps donnée
* ICalExport correspondant à la fonctionnalité 5 qui permet d'exporter des cours sur un fichier au format ICalendar
* roomOccupancyRate correspondant à la fonctionnalité 6 qui permet d'analyser le taux d'occupation des salles
* scheduleConflictCheck correspondant à la fonctionnalité 7 qui permet de voir les conflits d'emploi du temps au sein des données
  
Si rien n'est ajouté au nom de ces fichiers alors il s'agit de ceux gérant l'affichage dans la console.

Si leur nom est suivi du mot "Logic" alors il s'agit de ceux traitant les données nécessaires à cette fonctionnalité.

Si leur nom est suivi de "Test.spec" alors il s'agit des fichiers réalisant les tests unitaires des fonctions du type de fichier "Logic" associé.
  
## Autres fichiers
D'autres fichiers importants au bon fonctionnement de l'application sont les fichiers "parser.js" et "controller.js" qui forment à eux deux le parseur des données présentes dans le fichier data et les rendent utilisables pour les fichiers dans le dossier "logic". Ils sont présents dans le dossier "src" de l'application

Le fichier "App.js" est le fichier traitant l'affichage du menu de l'application et permettant l'accès aux diverses fonctionnalités du logiciel.

## Modules
Ce logiciel utilise les modules Node.js "colors", "vega", "vega-lite" et "jasmine". Veillez à ne pas importez d'autres modules offrant les mêmes fonctionnalités dans le cadre de la maintenance et de l'évolution du logiciel.

## Cahier de recettes
[Disponible ici](https://docs.google.com/document/d/1Upp7Rm8CYBxvOc-IZXgoeEHPexAzN5IkC7FFza5xY0I/edit?tab=t.0)

## Pistes d'évolution
N'hésitez pas à consulter l'onglet Issues du Github pour consulter les différentes propositions d'amélioration du logiciel ou pour en proposer vous même.

Une évolution possible serait de proposer aux utilisateurs de changer de langue à tout moment à partir du menu plutôt que d'afficher deux langues en simultané comme c'est le cas actuellement.
