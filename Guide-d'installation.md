# Installer le projet 

Ce est basé sur l'utilisation de [mviewer](https://mviewer.github.io/fr/), une application cartographique développée par la Région Bretagne sous le nom de Kartenn.

Le projet a été effectué avec une instance de serveur Apache (via l'installation de MAMP). Nous conseillons de télécharger [MAMP](https://www.mamp.info/en/windows/).

Nous recommandons de plus d'utiliser le logiciel [Visual Studio Code](https://code.visualstudio.com/)

## Avec git

## Sans git

Télécharger le [fichier zip](https://github.com/Augustin-Pierre/PDI_09_mviewer/archive/refs/heads/main.zip) du projet disponible sur le dépôt Github du projet. 

Dézipper le contenu du .zip dans les dossiers de déploiements Apache (ou dans une autre solution).


# Geoserver 

Le projet repose également sur l'utilisation de Geoserver, qui est une solution OpenSource permettant de générer des flux de données géographiques utilisables dans une application web. Le Geoserver sert uniquement à gérer les données qui seront stockées "en local" sur vos machines personnelles, et non les données qui existent déjà en flux sur Internet (notamment sur le server de l'OFB). 

## Installation du Geoserver

JAVA

Retenez bien l'endroit où vous avez installé Geoserver.

## Configuration du Geoserver

Avant d'utiliser le Geoserver, il convient 


Normalement, avec l'installation de Geoserver, ont été créé deux applications sur votre machine, qui sont 'Start Geoserver' et 'Stop Geoserver'. 
![image](https://github.com/user-attachments/assets/7904070f-12e2-497b-b0a0-22b0d2ae95c6)

Pour lancer le serveur pour la première fois, n'utilisez pas 'Start Geoserver'. Commencez par lancer 'Stop Geoserver' pour être sûr que le programme ne tourne pas en arrière-plan (Geoserver se lance parfois dès l'installation). 
Puis allez dans le dossier d'installation Geoserver, puis cherchez dans le dossier 'bin' le fichier 'startup.bat'. Lancez ce programme, et attendez jusqu'à que s'affiche le message 'Server:main: Started'. LAISSEZ CE PROGRAMME OUVERT tout le temps de l'utilisation du Geoserver, sinon cela fermera le Geoserver.



