![Schema JardnIOT](https://github.com/ClubCedille/jardiniot/blob/master/Garden-IOT.png)
**Contact pour plus d'information** : Rajkumar Jananjoy jananjoy(at)gmail.com

En ce moment, les 'sensors' ne sont pas connectés de manière sans fil à leur 'controller'. L'API n'est pas une API de type REST (les détails de l'architecture de l'API peuvent être trouvés [ici](https://github.com/ClubCedille/jardiniot/tree/master/serveur-web)), le 'controller' (l'ESP) communique avec le serveur/l'API via MQTT sur le Wi-Fi.