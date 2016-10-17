## Serveur
Le serveur serait un Raspberry Pi. On pourrait utiliser un Pi Zero, mais il faut aussi acheter les GPIO headers, car les pins ne sont pas incluses sur ce modèle. On pourra accéder à ce serveur afin de modifier nos préférences et connaître l'état de notre ou nos plantes. 

## Accès aux contrôles
Il y a un interface d'accès pour envoyer des commandes au serveur. On se connecte sur le serveur et si c'est un serveur PHP, on peut utiliser un formulaire pour modifier nos préférences qui seront écrites dans des fichiers de configuration. Chaque fichier de configuration porte le nom de la propriété et il contient la valeur de celle-ci. 

Voici un croquis d'une page qu'on devrait voir lorsqu'on se connectera à l'adresse IP du serveur à partir d'un navigateur web:
```
 ______________________________
|Status|   État de la plante   |
|------|   ‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾   |
|Config|   Températeur: 22 °C  |
|------|   Ventilation: 0 RPM  |
|Camera|   Humidité: 50%       |
|------|   Lampe: Activée      |
|      |                       |
|______|_______________________|
```

## Option base de données
Si on garde un historique des données (ex: température), il faut une base de données. Mais ce n'est pas une fonctionnalité nécessaire. On pourrait prendre une lecture à chaque minute et la sauvegarder. SQLite serait utile pour ça. 

## Logiciel de contrôle
C'est le logiciel qui s'occupe de contrôler les ventilateurs et la lampe. Il lit la température et l'humidité autour de la plante et prend ses décisions en fonctions des variables trouvées dans les fichiers de configuration. C'est lui, par exemple, qui active les ventilateurs à la bonne vitesse pour faire sortir la chaleur si jamais il fait trop chaud. 

Ce logiciel est exécuté sur le serveur et roule en permanence. Ce logiciel pourrait être écrit en C++. 

## Puces
Les microcontrôleurs auront probablement un firmware Arduino, donc le programme sera écrit en C. 
Alternativement, certains microcontrôleurs sont compatibles avec NodeMCU (lua).

## Alternative
Pour le serveur et le site web, on pourrait utiliser une backend qui fonctionne sur un langage comme Python. Le logiciel de contrôle pourrait être codé en Python et y être intégré, sauf que celui-ci devra toujours continuer à rouler en parallèle pour qu'il puisse prendre des décisions. Cela évite qu'on utilise des fichiers de variables. 
