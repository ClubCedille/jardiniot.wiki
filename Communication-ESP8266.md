## Adafruit Huzzah
Le huzzah vient avec le firmware nodeMCU. Le huzzah a été flash avec le firmware "ESP8266 NONOS SDK V2.0.0 20160810" avec le Espressif toolkit sous Windows. 

### Procédure pour Flasher le Huzzah
Pour Windows: 
- Télécharger le firmware sur le site d'Espressif https://espressif.com/en/support/download/sdks-demos
- Télécharger le Flash Download Tools https://espressif.com/en/support/download/other-tools
- Extraire le firmware. Les fichiers requis se trouvent dans /bin
- Ouvrir le fichier readme.md dans /bin/at et suivre les instructions pour "Flash size 32Mbit: 512KB+512KB"
- Associer les fichiers et addresses dans le Flasher tool. N'oublier pas de selectionner 32MBit pour le size.
- Appuyer et maintenir le bouton GPIO. Appuyer sur le bouton RST. Relâcher le bouton GPIO. La DEL devrait être faiblement allumé.
- Démarrer le processus.

-> Vérification: Connecter par série. Envoyer les commandes
 "AT+RST\r\n",
 "AT\r\n",
 "AT+GMR\r\n"