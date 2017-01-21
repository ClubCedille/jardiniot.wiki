## Serveur
Le serveur peut être n'importe quel ordinateur sur lequel on peut faire fonctionner du Python. Il faut aussi qu'il soit capable de se connecter sur un réseau et qu'il puisse communiqué avec le ESP8622 qui se connecte par WiFi. On pourra accéder à ce serveur afin de modifier nos préférences et connaître l'état de notre jardin. 

Le serveur Python sera fait en utilisant Pyramid. 

## Accès aux paramètres
Il y a aura interface d'accès pour envoyer des commandes au serveur. On se connecte sur le serveur, on peut utiliser un formulaire pour modifier nos préférences qui seront écrites dans des fichiers de configuration. 

## Communication
MQTT sera utilisé pour communiquer avec les ventilateurs et la lampe, lire la température et l'humidité, etc. Les messages seront échangés entre le serveur et le Arduino. C'est ce dernier qui dirige les senseurs et qui lit l'information provenant d'eux. 