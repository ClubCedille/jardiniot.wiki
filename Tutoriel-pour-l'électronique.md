# Introduction

Ce tutoriel vous permettra de travailler sur l'électronique et de faire de la programmation sans avoir à maîtriser tous les principes de base de l'électronique et du Arduino. Vous pourrez ainsi travailler avec le Arduino Mega 2560, le Huzzah ESP8266 et le DHT22 sans problème. 

# Outils utilisés

<img src="https://cloud.githubusercontent.com/assets/6194072/21875568/fce3b7e8-d84a-11e6-9cab-84fa1e072625.jpg" width="400">

* Un breadboard
* Un Arduino (Arduino Mega 2560 ou autre)
* Un Huzzah ESP8266 - sert au Wi-Fi
* Un DHT22 - senseur pour la température et l'humidité

Le breadboard sert à connecter l'électronique ensemble. Le Arduino est l'outil utilisé pour communiquer avec les modules connectés aux breadboard à l'aide des fils qui y sont connectés. 

![2017-01-11-222450](https://cloud.githubusercontent.com/assets/6194072/21876596/2de82d7c-d852-11e6-8709-2705ec9b5daa.jpg)

Notes: Le R dans RX3 veut dire "Receive" et le T dans TX3 veut dire "Transfert" 

# Installer l'IDE pour le Arduino (sur Linux)

1. Téléchargez l'IDE à partir du site web d'Arduino: https://www.arduino.cc/en/Main/Software
2. Extraire le fichier `.tar.xz`
3. Exécutez le script d'installation `install.sh` qui se trouve dans le répertoire extrait. Après l'installation, vous pouvez effacer ce répertoire. Un icône devrait apparaître sur votre bureau et dans vos menus. 
4. Démarrez l'IDE

### Configuration pour le Arduino

1. Connectez le Arduino à l'ordinateur. 
2. Allez dans le menu `Tools` puis dans `Board`. Sélectionnez `Arduino/Genuino Mega or Mega 2560` ou l'Arduino qui correspond au votre si vous utilisez un modèle différent. 
3. Allez dans `port` qui se trouve dans le même menu et sélectionnez le port qui correspond au votre. Son nom devrait être marqué à côté du port. Normalement, c'est celui qui commence par `/dev/ttyAMC0` et il peut parfois être `/dev/ttyAMC1`.
4. À ce moment-ci, si vous allez dans ce même menu et cliquez sur `Get Board Info`, l'IDE devrait être capable de détecter votre Arduino. 

### Configuration pour le projet

1. Allez dans le menu `Sketch`, puis dans `Include Library` et puis dans `Manage Libraries...`. 
2. Trouvez la bibliothèque `Adafruit Unified Sensoir by Adafruit` puis installez la. 
3. Trouvez la bibliothèque `DHT sensor library by Adafruit` et installez la. 

# Commencer à programmer

Vous pouvez maintenant coder. Lisez les commentaires dans le code pour comprendre ce que fait `void setup()` et `void loop()`. 

Exemple de code: 
```
void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial3.begin(115200);
}

void loop() {
  // put your main code here, to run repeatedly:
  while (Serial.available()) {
    Serial3.write(Serial.read());
  }
  while (Serial3.available()) {
    Serial.write(Serial3.read());
  }
}
```
Pour exécuter le code, appuyez sur le bouton `Upload` qui en fera la compilation et enverra le code au Arduino. Ouvrez le `Serial Monitor` ce qui vous permettra d'entrer des commandes. Les commandes se trouvent ici: https://www.itead.cc/wiki/ESP8266_Serial_WIFI_Module

Vous devez sélectionner `115200 baud` comme vitesse de transmission, ce qui est la vitesse optimale et elle correspond à la vitesse des ports séries de l'exemple ci-dessus. Utilisez aussi `Both NL & CL` comme retour de ligne. 

Avec l'exemple ci-dessus, vous pouvez communiquer avec le Arduino par le `Serial Monitor`. Écrivez la commande `AT` et vous devriez recevoir `Ok`. Utilisez les commandes trouvées dans le wiki du lien précédant. 

# FAQ

#### Mon Arduino n'est pas détecté par l'IDE

Fermez l'IDE et rouvrez le. 

#### J'obtiens l'erreur `avrdude: ser_open(): can't open device "/dev/ttyACM1": Permission denied`

Vous n'avez pas les droits d'accès pour votre port de communication. Exécuter la commande `sudo chmod 666 /dev/ttyACM1` sur le même port que celui inscrit dans le message d'erreur. 

#### Pourquoi cette section est-elle importante?

Parce que ça vous évite de refaire toute la recherche que Charles a faite. Évidemment, dans la vie il faut être débrouillard et savoir utiliser Google, mais faire de la documentation ça sauve du temps aux autres. Ce projet et open-source et vise à aider les autres. Il leur faudra de la documentation à eux aussi pour modifier le projet à l’accommoder à leurs besoins. 

# Références:

* Fonctions Arduino: https://www.arduino.cc/en/Reference/HomePage
* Commandes AT: https://www.itead.cc/wiki/ESP8266_Serial_WIFI_Module
