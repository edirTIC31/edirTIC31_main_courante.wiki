# Retour sur expérience du Rio Loco 2015

### 1 - Quelques mots sur le dispositif
Le dispositif Croix-Rouge française déployé pour le Rio Loco 2015 est le plus gros dispositif mis en place par l'Unité Locale de Toulouse pour l'année, le marathon de Toulouse étant géré par la DD.

![rio_loco_2015_plan](http://www.rio-loco.org/documents/10180/946284/Carte_RioLoco_2015.jpg/7ab88a2b-6248-4e3e-8956-0da6dc6f24d5?t=1432224811000?t=1432224811000)

Le dispositif se concentre sur **un PC situé derrière la scène Pont-Neuf** (au Nord de la Prairie des Filtres, au niveau de l'espace "orga") et sur 3 postes de secours avancées : 
* le **Poste de Secours Avancé Pont-Neuf** (PSANF), le plus proche de la scène Pont-Neuf
* le **Poste de Secours Avancé Cours Dillon** (PSACD), situé dans l'axe de circulation principale du Rio Loco (au niveau des tentes de ventes)
* le **Poste de Secours Avancé Village** (PSAV), situé juste derrière la scène Village

![rio_loco_2015_dispositif](https://raw.githubusercontent.com/edirTIC31/edirTIC31_main_courante/master/pictures/rio_loco_2015/rio_loco_2015_dispositif.png)

Au plus fort de l’événement, 2 binômes pour chaque PSA (détachement "Sierra") parcourent le secteur qui leur est attribué. 

**Un ou plusieurs LAT** ("Dauphin") sont chargés, sur les gros dispositifs, de s'occuper des tâches annexes (transmettre et transporter du matériel entre les différents PSA et le PC). 

### 2 - Organisation du PC 
Au sein du PC se trouvent deux radio "principales", qui appartiennent à deux réseaux distincts : 
* le réseau dit **réseau relayé** : ce réseau est relayé depuis les infrastructures relais radio (ici celle située sur les toits du CHU Rangueil) et est utilisé à la fois pour communiquer avec les Capelles pour la départ des équipes et des VPS
* le réseau dit **réseau tactique** : ce réseau est le réseau propre au dispositif. C'est la fréquence "commune" entre tout les bénévoles présents sur le dispositif, pour annoncer la prise en charge d'une victime, l'ouverture d'un PSA, la fermeture d'un PSA, un "check" effectif, ...

De manière générale, chaque PSA ou binôme en déplacement communique seulement avec le PC et demande l'autorisation au PC pour une communication directe entre deux PSA (ou autres) s'il y a en besoin. Le PC est également en lien directe avec la sécurité sur le site pour - par exemple - demander le déploiement du médecin sur un PSA.

Le PC tient en plus à jour une **main courante manuscrite**, retraçant l'essentiel de chaque message radio : 
* les messages radio "victimes" (prise en charge des victimes, demande d'un médecin sur le PSA, fin de l'intervention sur une victime, ...)
* les messages sur la gestion des effectifs (arrivée d'un équipier sur un PSA, rotation d'une équipe, ...)
* les messages d'ouverture (ou de fermeture) de PSA (ou du PC)

Cette main courante existe pour des raisons opérationnelles et légale. 

Parallèlement, si le responsable de la sécurité le demande, le PC peut transférer aux PSA et aux Sierra (équipes pédestres détachées d'une équipe fixe) un message important (p.ex. un enfant échappe à la vigilance de ses parents). 

Le PC est également relié à une ligne de téléphone fixe avec le SAMU et les pompiers pour qu'en cas d'urgence, le PC soit immédiatement prévenu même si les deux réseaux radio sont occupés. Par ailleurs, lors de l’ouverture et de la fermeture du PC, le SAMU et les pompiers sont prévenus et un numéro de dossier est attribué.

### 3 - Prise en charge d'une victime
Lorsqu'une victime est prise en charge, l'équipe en charge de la victime appelle le PC pour demander un numéro de victime. Idéalement, voilà comment les choses se passe au niveau de la radio (en prenant le PSAV comme exemple) : 

1. "PC de PSAV."

2. "PSAV de PC. Transmettez."

3. "PC de PSAV. Demande d'un numéro de victime pour un Foxtrot 29, plaie simple sur la main gauche. À vous."

4. "PSAV de PC. Ce sera Victor 6 pour Foxtrot 29, plaie simple sur la main gauche. À vous."

5. "PC de PSAV. Confirmation pour Victor 6 pour Foxtrot 29, plaie simple sur la main gauche. À vous."

6. "PSAV de PC. Bien noté, à vous."

7. "PC de PSAV. Merci. Terminé."

À chaque fois, c'est à celui qui à commencé l'appel qui doit la terminer. Ici, on peut voir que le PSA demande un numéro pour une victime de sexe féminin de 29 ans ("Foxtrot 29") présentant une plaie simple à la main gauche. Le PC attribue à cette victime le numéro 6 ("Victor 6"), s'agissant en toute logique de la sixième victime à être prise en charge sur le dispositif, depuis l'ouverture du PC. Dès lors, tout message concernant cette victime sera précédé de "l'indicatif" de cette victime ("Victor 6 Foxtrot 29"), jusqu'à la fin de la prise en charge de la victime. 

Au niveau de la main courante, c'est exactement pareil : on note le numéro, le sexe, l'âge (approximatif si l'âge exact n'est pas connu) et la raison de sa prise en charge. 

Il arrive dans certain cas que la PSA n'indique pas toutes les informations concernant une victime. Dans ce cas, une recoupe est faite soit à la toute fin du dispositif, lorsque c'est plus calme, afin de boucher les trous, soit aux Capelles (ou ailleurs). 

### 4 - A propos de la main courante
La main courante, pour le moment complètement manuscrite (même si le 19 juin une macro EXCEL a été utilisée en parallèle, dérivé de la plateforme eBrigade ([lien Sourceforge eBrigade](http://sourceforge.net/projects/ebrigade/)). 

Elle regroupe, comme dit précédemment, chacun des échanges radio effectués durant le dispositif. Elle sert de preuve regroupant : 

1. l'heure de l'échange

2. l'émetteur du message

3. le destinataire du message

4. le contenu du message (résumé)

Le but du jeu est que cette main courante soit la plus fidèle possible, sans toutefois être trop longue à remplir.