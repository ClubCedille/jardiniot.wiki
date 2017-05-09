## Table des matières

1. Mise en place du serveur MQTT
2. Mise en place du connecteur MQTT-BD
3. Mise en place de l'API

### Mise en place du serveur MQTT

Il suffit d'installer un serveur MQTT. Le projet JardinIoT utilise Mosquitto.

- Debian/Ubuntu: `apt-get install mosquitto`
- OSX/macOS avec Homebrew: `brew install mosquitto`

On peut ensuite restreindre l'accès au serveur MQTT en modifiant le fichier `mosquitto.conf`, mais dans un environnement de développement local, il n'est pas nécessaire de faire un gestion des accès. On peut ensuite lancer Mosquitto:

- Debian/Ubuntu: `mosquitto` ou `mosquitto -d` pour le lancer en arrière plan. (N.-B. On peut modifier le port en ajoutant l'attribut `-p` suivi du numéro de port désiré)
- OSX/macOS avec Homebrew: `brew services start mosquitto`

Par défaut, le serveur Mosquitto roule sur le port 1883. On peut se servir du client MQTTBox pour s'assurer que tout fonctionne correctement: [http://workswithweb.com/mqttbox.html](http://workswithweb.com/mqttbox.html)

Lors de l'ajout d'un nouveau client MQTT dans MQTTBox, il est important de spécifier l'IP du serveur, son port et le protocole à utiliser (WebSockets est sélectionné par défaut, il faut sélectionner mqtt tcp).


### Mise en place du connecteur MQTT-BD

```sh
cd jardiniot/serveur-web/api/
npm install sqlite3 mqtt
node connector.js
```

(N.-B.: Il faut modifier les infos de connexion au serveur MQTT dans le header du fichier connector.js)

### Mise en place de l'API

```sh
cd jardiniot/serveur-web/api/
npm install sqlite3 #si ce n'est pas déjà fait
node api.js
```