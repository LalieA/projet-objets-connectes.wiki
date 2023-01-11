# Description du projet

L'objectif de ce projet est de proposer un système reliant un véhicule automobile et une application mobile permettant d’utiliser les données de la voiture en temps réel, dans le but de conseiller l’utilisateur dans sa conduite et l'inviter à adopter une conduite éco-responsable. Cela se traduit par un tableau de bord et des conseils de conduite en temps réel ainsi que d'une rétrospective des trajets passés, pour réduire la consommation de carburant en adoptant des gestes simples.

## L'équipe
Notre équipe est composée de :
* Lalie Arnoud, développeuse embarquée côté bluetooth / applicatif et prototypage matériel
* Quentin Blasiak, développeur embarqué côté OBD-II / CAN
* Rémi Pache--Petitcolas, développeur Flutter pour l'application mobile

# Problématique

En vue du contexte et des enjeux environnementaux actuels, il est de plus en plus important de poursuivre nos efforts dans la réduction de nos consommations d’énergies ainsi que des émissions de particules fines et de CO2. Ainsi, notre projet s'inscrit dans un cadre de revalorisation des véhicules thermiques en donnant la possibilité à leurs utilisateurs d'être informés de leurs écarts ou non par rapport à une conduite optimale de leur véhicule, qui pourrait tout à fait être un véhicule ancien (au tableau de bord bien souvent minimaliste), le protocole OBD-II ayant fait son apparition au début des années 2000.

Comment récupérer des données pertinentes depuis la prise diagnotique OBD-II d'une voiture pour analyser la conduite de son utilisateur ?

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
  
Afin de se rapprocher au mieux des objectifs présentés dans la section problématique et avec le temps que nous avions pour travailler sur ce projet, nous avons réussi à créer un prototype qui, à l'heure actuelle, collecte toutes les données disponibles sur les modèles suivants : 
* Citroën C3 II de 2010.
* Peugeot 508 Hybride de 2012

Sur ces modèles, les données disponibles sont a minima :
* Charge moteur calculée en %, PID `0x04`
* Température du liquide de refroidissement moteur en °C, PID `0x05`
* Pression d’admission absolue en kPa, PID `0x0B`
* Régime moteur en tours/min, PID `0x0C`
* Vitesse du véhicule en km/h, PID `0x0D`
* Température d’air d’admission en °C, PID `0x0F`
* Débit d’air mesuré par le débitmètre en g/s, PID `0x10`
* Pression de carburant dans la rampe d’injection en kPa, PID `0x23`

Ces données sont très probablement disponibles également sur d'autres véhicules mais nous n'avons pas eu l'occasion de réellement travailler sur d'autres modèles que ceux-ci.

Voici une photo du branchement effectué lors des tests : 

![Photo_Projet](https://user-images.githubusercontent.com/120036074/211567085-80c0f8b2-be94-4111-8c1c-efbf6b0646e9.jpg)
 
Après un traitement des données, nous pouvons obtenir différentes représentations comme par exemple les deux courbes suivantes, comparant l'évolution de la vitesse et du régime moteur sur un trajet de test, en fonction du temps :
 
![vitesse_regime](https://user-images.githubusercontent.com/120036074/211357325-6c078a29-eb1c-4fb1-b862-23e47ba056fe.png)


L'application permet un traitement des données et un affichage plus ergonomique. Le but initial était d'afficher en temps réel les données de conduite et de donner des conseils de conduite. Cependant, n'étant pas parvenus à faire communiquer l'application avec la carte Arduino, celle-ci simule le résultat que l'on aurait dû obtenir à postériori.

Dans l'application, on peut utiliser le bouton "Importer des données" pour importer une trace de trajet enregistrée depuis l'arduino. Une fois la trace importée, la simulation se lance. En temps réel, on voit alors évoluer le compte-tours et le compteur de vitesse.

En plus du retour direct, l'application donne des conseils de conduite (en rouge). Elle trace également des courbes représentant l'historique de la vitesse et du régime moteur.

![app_arret](https://github.com/LalieA/projet-objets-connectes/blob/main/doc/app2.png?raw=true) ![app_marche](
https://github.com/LalieA/projet-objets-connectes/blob/main/doc/app3.png?raw=true)

Une vidéo de démonstration est disponible à l'adresse suivante : https://youtu.be/ifklnxkWpAQ


Nous avons malheureusement rencontré quelques difficultés décrites dans la partie "Bilan du projet" indépendantes de notres volonté, qui ne nous ont pas permis de réaliser un prototype de bout-en-bout (de la collecte des données à l'affichage en temps réel dans l'application), sans passer par un ordinateur intermédiaire.
 

# Budget approximatif
## Coût matériel
 
Le matériel utilisé pour réaliser ce prototype a été entièrement fourni et est toujours disponible au FabLab de l'Ensimag, et coûterait au grand maximum une petite centaine d'euros afin de le reproduire chez soi.
 
Le soucis reste d'avoir une voiture compatible avec le protocole CAN sur l'OBD-II et possédant une grande variété de données proposées par le constructeur, ce qui n'a pas été forcément le cas pour nous au début et nous a bloqué pendant une bonne partie du projet. De plus, plusieurs sites donnant la compatibilité des voitures avec le protocole s'avéraient après nos tests erronés. Le meilleur moyen de savoir si la voiture est compatible reste de tester le projet dessus.
 
## Temps de travail
 
Comme présenté ci-dessus, la difficulté en terme de moyens est de trouver une voiture compatible. C'est pourquoi nous avons passé beaucoup de temps pour mettre en place la prise en charge du protocole CAN OBD-II (nous ne savions pas que le problème venait de la non compatibilité de notre véhicule et cherchions une erreur dans notre code et/ou nos branchements), tout en étant ralenti par les problèmes de connectiques fragiles entre la prise OBD et son adaptateur qui ont nécessité plusieurs soudures et causé des pertes de temps.
 
Nous pouvons dire qu'en plus des séances de projet proposées (en moyenne 2h15 par semaine) nous avons ajouté environ 10h de travail personnel cumulé sur ce projet pour l'ensemble du groupe.


# Bilan du projet
Ce projet est une base solide pour un travail d'exploitation des données disponibles sur la prise de diagnostique d'un véhicule automobile : il permet bien de récupérer ces données, de pouvoir les traiter, de les afficher sur une application cliente et, comme nous l'avons vu dans l'exemple précédent, d'étudier la conduite de l'utilisateur. Nous pouvons dire que compte tenu des ressources à notre disposition, nous avons répondu à notre problématique.
 
Le principal point que nous avons observé durant le projet est que les données proposées par le système de diagnotique d'un véhicule dépend de ce que le constructeur autorise à montrer, malgré le fait que le protocole OBD-II réponde à une norme ISO. C'est pour cela que nous ne pouvons actuellement n'accéder qu'aux données correspondant aux PIDs présentés précédemment.

De plus, nous avons rencontré plusieurs difficultés liées aux conditions de développement qui nécessitent d'avoir un véhicule à disposition, et du matériel fourni par le FabLab qui n'est pas toujours d'une très grande fiabilité et nous a fait perdre beaucoup de temps. Ce fut le cas notamment du module bluetooth qui, malgré nos différentes configurations (changement de carte Arduino, changement de module bluetooth, changement du schéma de branchements, vérification au multimètre du pont diviseur de tension et de la tension dans la breadboard, ...), n'a pas réussi à fonctionner à chaque fois. Nous avons donc préféré remplacer la liaison bluetooth entre le prototype et l'application par un système d'export/import des données récoltées. Nous n'avons donc pas de visualisation en temps réel des données sur l'application, mais nous les avons a posteriori.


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