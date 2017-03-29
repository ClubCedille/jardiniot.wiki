## Table des matières

1. Mise en place du serveur MQTT
2. Mise en place du serveur PostgreSQL
3. Mise en place du connecteur MQTT-PostgreSQL
4. Mise en place de l'API

### Mise en place du serveur MQTT

Il suffit d'installer un serveur MQTT. Le projet JardinIoT utilise Mosquitto.

- Debian/Ubuntu: `apt-get install mosquitto`
- OSX/macOS avec Homebrew: `brew install mosquitto`

On peut ensuite restreindre l'accès au serveur MQTT en modifiant le fichier `mosquitto.conf`, mais dans un environnement de développement local, il n'est pas nécessaire de faire un gestion des accès. On peut ensuite lancer Mosquitto:

- Debian/Ubuntu: `mosquitto` ou `mosquitto -d` pour le lancer en arrière plan. (N.-B. On peut modifier le port en ajoutant l'attribut `-p` suivi du numéro de port désiré)
- OSX/macOS avec Homebrew: `brew services start mosquitto`

Par défaut, le serveur Mosquitto roule sur le port 1883. On peut se servir du client MQTTBox pour s'assurer que tout fonctionne correctement: [http://workswithweb.com/mqttbox.html](http://workswithweb.com/mqttbox.html)

Lors de l'ajout d'un nouveau client MQTT dans MQTTBox, il est important de spécifier l'IP du serveur, son port et le protocole à utiliser (WebSockets est sélectionné par défaut, il faut sélectionner mqtt tcp).


### Mise en place du connecteur MQTT-PostgreSQL

- Debian/Ubuntu: `sudo apt-get install postgresql-9.4 postgresql-client-9.4`
- OSX/macOS avec Homebrew: `brew install postgresql`
- Autres/Plus d'infos: [https://www.postgresql.org/download/](https://www.postgresql.org/download/)

Ensuite:

```sh
su postgres
psql -f [fichier de génération de la BD] postgres
```
(N.-B.: Ces étapes vont bientôt changer puisque le fichier de génération de la BD va être modifié.)

### Mise en place du connecteur MQTT-PostgreSQL

Il faut s'assurer que Node.JS soit installé. Ensuite, il faut modifier les informations de connexion dans le fichier `connector.js` (elles se trouvent dans l'en-tête du fichier).

Finalement: `node connector.js`

### Mise en place de l'API

`node api.js`