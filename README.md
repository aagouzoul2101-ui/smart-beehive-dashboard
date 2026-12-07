# Smart Beehive - Interface Web (Couche 4)

Ce projet contient l'interface utilisateur (Dashboard) du système SmartHive. Elle a été développée en HTML, CSS et JavaScript pour afficher les données d'une ruche intelligente en temps réel.

## Fonctionnalités
- Affichage des mesures (Température, Humidité, Poids).
- Interface moderne avec des cartes et des icônes (Material Design Icons).
- Zone d'alertes.
- Connexion via WebSocket à Node-RED pour recevoir les données MQTT.

## Architecture
Le projet communique avec Node-RED. 
- **Node-RED** reçoit les données du broker MQTT et les envoie via WebSocket.
- **L'interface (ce repo)** écoute le WebSocket et met à jour l'affichage.

## Comment lancer le projet ?
1. S'assurer que le flow Node-RED est lancé et écoute sur le chemin `/ws`.
2. Ouvrir le fichier `index.html` dans un navigateur.
3. Envoyer des données depuis un client MQTT (ex: HiveMQ) pour voir les valeurs se mettre à jour.
