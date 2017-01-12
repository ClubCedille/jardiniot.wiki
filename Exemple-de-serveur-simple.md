# Exemple de serveur simple sur le ESP8266

Ce document explique comment faire un serveur très simple sur le ESP8266 et envoyer du texte clair à un fureteur. Elles sont à suivre dans l'ordre pour arriver au bon résultat. Les commandes sont entrées dans le Serial Monitor de l'IDE du Arduino. 

On utilisera les commandes AT trouvées ici: https://www.itead.cc/wiki/ESP8266_Serial_WIFI_Module

### Se connecter au réseau

Il faut se connecter au réseau: 
```
AT+CWJAP="ssdi","password"
```
On peut obtenir le statu du Wi-Fi comme ceci: 
```
AT+CIFSR
```

### Démarrer un serveur

Mettre le ESP en mode pour accepter plus d'une connexion: 
```
AT+CIPMUX=1
```
Le mode 1 ouvre les ports. On écoute le port 8080.
```
AT+CIPSERVER=1,8080
```
On met un délais de timeout (en secondes) au serveur:
```
AT+CIPSTO=300
```
Vérifier le statu du serveur:
```
AT+CIPSTATUS
```

### Se connecter au serveur avec un fureteur

Obtenir le l'adresse IP du ESP
```
AT+CIFSR
```
Vous obtiendrai de quoi similaire à ceci (STAIP étant l'IP du ESP): 
```
+CIFSR:APIP,"192.168.4.1"
+CIFSR:APMAC,"5e:cf:7f:88:ba:e6"
+CIFSR:STAIP,"192.168.1.127"
+CIFSR:STAMAC,"5c:cf:7f:88:ba:e6"
```

Se connecter à l'IP de `STAIP` au port 8080

Par exemple, dans le browser, se connecter à: `http://192.168.1.127:8080/`

Un message d'entête HTTP s'affichera dans le Serial Monitor, similaire à ceci:
```
IPD,0,326:GET / HTTP/1.1
Host: 192.168.1.127:8080
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:50.0) Gecko/20100101 Firefox/50.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Connection: keep-alive
Upgrade-Insecure-Requests: 1
```

Obtenir le `id` de la connexion: 
```
AT+CIPSTATUS
```
Le message affiché sera similaire à ceci:
```
STATUS:3
+CIPSTATUS:0,"TCP","192.168.1.130",52676,8080,1
```

Le premier nombre est le `id` et il est `0`.

On peut maintenant envoyer des données à cette connexion. Par exemple, on enverra 10 octets à la connexion ayant ce `id`. 
```
AT+CIPSEND=0,10
```

Écrivez 10 bytes dans le Serial Monitor, exemple: `AlexandreX`. Les données s'afficheront dans le fureteur. 

