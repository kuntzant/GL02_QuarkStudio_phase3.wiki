### Guide de démarrage utilisateur

Bienvenue dans le guide de démarrage utilisateur. Ce guide vous aidera à prendre en main l'application de gestion des salles et à utiliser ses principales fonctions.

## Table des matières
1. [Installation](#installation)
2. [Menu Principal](#menu-principal)
3. [Fonctionnalités](#fonctionnalités)
    - [Recherche des salles par cours](#recherche-des-salles-par-cours)
    - [Afficher la capacité des salles](#afficher-la-capacité-des-salles)
    - [Afficher la disponibilité des salles](#afficher-la-disponibilité-des-salles)
    - [Trouver des salles libres pour un créneau donné](#trouver-des-salles-libres-pour-un-créneau-donné)
    - [Exporter des cours au format iCalendar](#exporter-des-cours-au-format-icalendar)
    - [Vérifier les conflits d'emploi du temps](#vérifier-les-conflits-demploi-du-temps)
    - [Analyser le taux d'occupation des salles](#analyser-le-taux-doccupation-des-salles)
4. [Utilisation](#utilisation)
5. [Notes](#notes)

## Installation
1. Cloner le dépôt :
    ```bash
    git clone <repository-url>
    ```
2. Naviguer dans le répertoire du projet :
    ```bash
    cd GL02_QuarkStudio_phase3
    ```
3. Installer les dépendances :
    ```bash
    npm install
    ```

## Menu Principal
Pour démarrer l'application, exécutez :
```bash
node src/App.js
```
Vous verrez le menu principal avec les options suivantes :
```
===============================
 Menu Principal
 Main Menu
===============================
[1] Rechercher des salles associées à un cours
[1] Search for rooms associated to a class
[2] Afficher la capacité maximale des salles
[2] Show the rooms' maximum capacity
[3] Afficher la disponibilités des salles
[3] Show the rooms' availability
[4] Afficher les salles libres pour un créneau donné
[4] Show the free rooms for a given time
[5] Exporter des cours au format iCalendar
[5] Export classes in iCalendar format
[6] Vérifier des conflits d’emploi du temps
[6] Check schedule conflicts
[7] Analyser l’occupation des salles
[7] Analyze the rooms' occupancy rate
[0] Arrêter le programme
[0] Stop the program
===============================
```

## Fonctionnalités

### Recherche des salles par cours
Sélectionnez l'option `[1]` pour rechercher les salles associées à un cours spécifique. Vous serez invité à entrer le code du cours (ex: MT01).

### Afficher la capacité des salles
Sélectionnez l'option `[2]` pour afficher la capacité maximale d'une salle spécifique. Vous serez invité à entrer le numéro de la salle (ex: N101).

### Afficher la disponibilité des salles
Sélectionnez l'option `[3]` pour afficher la disponibilité des salles. Vous serez invité à entrer le numéro de la salle (ex: N101).

### Trouver des salles libres pour un créneau donné
Sélectionnez l'option `[4]` pour trouver des salles libres pour un créneau horaire donné. Vous serez invité à entrer le jour et la plage horaire (ex: L puis 10:00-12:00).

### Exporter des cours au format iCalendar
Sélectionnez l'option `[5]` pour exporter des cours au format iCalendar. Vous serez invité à sélectionner les cours que vous souhaitez exporter en les séparant par des virgules (ex: MT01,MT02).

### Vérifier les conflits d'emploi du temps
Sélectionnez l'option `[6]` pour vérifier les conflits d'emploi du temps. L'application vérifiera s'il y a des créneaux horaires qui se chevauchent dans la même salle afin de les afficher.

### Analyser le taux d'occupation des salles
Sélectionnez l'option `[7]` pour analyser le taux d'occupation des salles. L'application affichera les statistiques sur l'utilisation des salles et vous permettra de classer les salles par taux d'occupation ou capacité. De plus, un graphique sera généré.

## Utilisation
Après avoir sélectionné une option dans le menu principal, suivez les invites pour entrer les informations requises. Une fois l'opération terminée, il vous sera demandé si vous souhaitez effectuer une autre action. Entrez `O` / `OUI` / `Y` / `YES` pour continuer, ou `N` / `NON` / `NO` pour arrêter le programme.

## Notes
- Les horaires de fonctionnement sont considérés entre 8h00 et 20h00.
- Les jours sont formatés comme suit : L, MA, ME, J, V, S.
- Les créneaux horaires doivent être entrés au format hh:mm-hh:mm ou hhhmm-hhhmm.
