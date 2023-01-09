# Description du projet

L'objectif de ce projet est de proposer un système reliant un véhicule automobile et une application mobile permettant d’utiliser les données de la voiture en temps réel, dans le but de conseiller l’utilisateur dans sa conduite et l'inviter à adopter une conduite éco-responsable. Cela se traduit par un tableau de bord et des conseils de conduite en temps réel ainsi que d'une rétrospective des trajets passés, pour réduire la consommation de carburant en adoptant des gestes simples.

## L'équipe
Notre équipe est composée de :
* Lalie Arnoud, développeuse embarquée côté bluetooth / applicatif et prototypage matériel
* Quentin Blasiak, développeur embarqué côté OBD-II / CAN
* Rémi Pache--Petitcolas, développeur Flutter pour l'application mobile

# Problématique

En vue du contexte et des enjeux environnementaux actuels, il est de plus en plus important de poursuivre nos efforts dans la réduction de nos consommations d’énergies ainsi que des émissions de particules fines et de CO2. Ainsi, notre projet s'inscrit dans un cadre de revalorisation des véhicules thermiques en donnant la possibilité à leurs utilisateurs d'être informés de leurs écarts ou non par rapport à une conduite optimale de leur véhicule, qui pourrait tout à fait être un véhicule ancien (au tableau de bord bien souvent minimaliste), le protocole OBD-II ayant fait son apparition au début des années 2000.

# Matériel utilisé

Nous avons réalisé ce prototype avec le matériel suivant :
- 1x [Arduino Uno](https://www.gotronic.fr/art-carte-arduino-uno-12420.htm)
- 1x [module Bluetooth HC05](https://www.gotronic.fr/art-module-bluetooth-hc05-26097.htm)
- 1x [kit CAN OBD-II](https://www.gotronic.fr/art-kit-obd-ii-can-bus-114991438-27341.htm) ([Documentation](https://docs.longan-labs.cc/1030001/))
- 1x [Breadboard](https://www.gotronic.fr/art-plaque-de-montage-rapide-6858.htm) et [câbles jumper](https://www.gotronic.fr/art-pack-de-cables-de-connexion-12411.htm)
- 1x résistance 1kΩ
- 1x résistance 2,2kΩ

Le schéma de branchement, le guide d'installation et la documentation utilisateur sont disponibles dans le README du dépot du projet.


# Scénario d'utilisation
 
## Utilisation actuelle
 
Afin de se rapprocher au plus des objectifs présentés dans la section problématique, notre prototype actuellement récupère via l'Arduino, toutes les données possibles sur le modèle de voiture suivant : Citroën C3 de 2010.
 
Sur ce modèe les données disponible sont :
- Charge moteur calculée en %, PID 0x04
- Température du liquide de refroidissement moteur en °C, PID 0x05
- Pression d’admission absolue en kPa, PID 0x0B
- Régime moteur en tours/min, PID 0x0C
- Vitesse du véhicule en km/h, PID 0x0D
- Température d’air d’admission en °C, PID 0x0F
- Débit d’air mesuré par le débitmètre en g/s, PID 0x10
- Pression de carburant dans la rampe d’injection en kPa, PID 0x23
 
Après traitement des données nous obtenons par exemple les deux courbes suivantes, reliant la vitesse et le régime moteur, sur un trajet test :
 
![vitesse_regime](https://user-images.githubusercontent.com/120036074/211357325-6c078a29-eb1c-4fb1-b862-23e47ba056fe.png)
 
Nous avons malheureusement rencontré des problèmes sur la liaison bluetooth, la liaison entre l'application et la carte Arduino à été faite par un transfert de fichier.
 
[VOIR CE QU'ON PEUT FAIRE SUR L'APPLICATION ET DIRE CE QU'ON PEUT AFFICHER]
 
 
## Utilisation voulu
 
Le principal point observé durant le projet est que les données proposées dans le calculateur de la voiture dépendent de ce que le constructeur autorise à montrer. C'est pourquoi nous pouvons actuellement accéder uniquement à la liste des PID ci-dessus.
 
Suivant la liste des objectifs proposés dans le cahier des charges, les données nous permettent d'observer si le conducteur ne se situe pas en sous ou sur régime, ce qui est possible de détecter via l'application.


# Budget approximatif
 
## Coût Matériel
 
Le matériel utilisé est entièrement fourni et disponible au fablab et coûterait au maximum une centaine d'euros afin de le reproduire chez soi.
 
Le souci reste d'avoir une voiture compatible avec le protocole CAN et possédant une grande variété de données proposées par le constructeur, ce qui n'à pas été forcément le cas pour nous au début, bloquant le proje dans sa réalisation.
 
De plus, plusieurs sites donnant la compatibilité des voitures avec le protocole s'avéraient après nos tests erronés. Le meilleur moyen de savoir si la voiture est compatible reste de tester le projet dessus.
 
## Temps de travail
 
Comme présenté ci-dessus, la difficulté en terme de moyen est de trouver une voiture compatible c'est pourquoi nous avons passé beaucoup de temps pour mettre en place le protocole CAN (nous ne savions pas que le problème venais de la non compatibilité au début) tout en étant ralenti par les problème de connectique fragile entre la prise OBD et son adaptateur.
 
Nous pouvons dire qu'en plus des séances proposées (en moyenne 2h15 par semaine) nous avons ajouté environ 3h de travail personnel sur ce projet.


# Bilan du projet
Ce projet permet bien re récupérer des données d'une voiture en temps réel afin de pouvoir les traiter. Même si les composants hardware nous on posé problème, nous pouvons bien observé un tracé de vitesse et étudier si le comportement du conducteur aurait pu être amélioré dans son utilisation de l'accélérateur et de sa boîte de vitesse.


# Poursuite du travail
Bien que dans l'état actuel du développement notre prototype soit assez minimal, le projet reste néanmoins très ambitieux et propose une excellente base pour une poursuite du travail. Nous pourrions imaginer les améliorations suivantes :
* Depuis l'Arduino, implémenter un algorithme permettant de vérifier les PIDs pris en charge par le véhicule et configurer à la volée l'interface de l'application en fonction de ce qui est visualisable ou non
* Depuis l'Arduino, prototyper et implémenter la prise en charge d'autres protocoles de récupération des données, comme le KWP2000, qui permettrait de rendre compatible le module avec une plus large gamme de véhicules datant d'avant 2010 (et aussi, avec un adaptateur, pouvoir l'exporter aux 2 roues)
* Depuis l'application mobile, pouvoir visualiser les données en temps réel, sous la forme d'un tableau de bord virtuel
* Depuis l'application mobile, pouvoir configurer le type de retour en fonction des préférences de l'utilisateur : retour en temps réel (tableau de bord, avec ou sans conseils), retour uniquement par des rétrospectives (après chaque trajet, chaque jour, chaque semaine, chaque mois, ...), etc.
* Depuis l'application mobile, pouvoir proposer des conseils en temps réel sur la conduite :
    * Anticipation du freinage et vérification de l’utilisation du frein moteur lors des phases de freinage doux
    * Vérification de l’optimisation du rapport de vitesse
    * Analyse des types d’accélérations (conduite plus ou moins nerveuse)
    * Affichage de la consommation instantanée et de la consommation moyenne
    * Vérification du moteur allumé à l’arrêt
    * Calcul du temps d’arrêt en embouteillages pour conseiller d’arrêter le moteur au moment optimum
    * Divers rappels d’entretien du véhicule : pression des pneus, vérification des éclairages, passage du contrôle technique, prochaine révision
    * Rappel d'extinction des feux après être sorti d’un tunnel

* Dans le cadre d'une simulation de l'industrialisation du projet, imaginer une architecture de données à grande échelle proposant une base de données répartie dans laquelle seraient présentes toutes les informations récoltées lors des trajets des utilisateurs, et y effectuer des analyses statistiques pour proposer des conseils de conduite plus pertinents (ex: déduire un comportement moyen du moteur pour la conduite d'une voiture X de telle année en fonction de tous les utilisateurs qui en possèdent une et utilisent ce module).

# Références
* [PIDs de l'OBD-II](https://en.wikipedia.org/wiki/OBD-II_PIDs)
* [Protocoles, modes et PIDs de la norme OBD-II](https://www.elm327.fr/norme-obd/modes-obd/)
* [Protocoles OBD-II supportés par les véhicules](https://obdplanet.com/obd2-protocol/#Which_OBD2_protocol_is_supported_by_my_vehicle)
* [Documentation du kit de développement CAN-Bus OBD-II](https://docs.longan-labs.cc/1030002/), et [dépôt GitHub du fabriquant](https://github.com/Longan-Labs/Serial_CAN_Arduino)
* [Documentation du module Bluetooth HC-05](https://www.gotronic.fr/pj2-guide-de-mise-en-marche-du-module-bluetooth-hc-1546.pdf)
* Point d'entrée vers une extension au protocole KWP2000 : [Projet Arduino permettant d'envoyer des paquets de diagnostique aux véhicules du groupe PSA](https://github.com/ludwig-v/arduino-psa-diag)