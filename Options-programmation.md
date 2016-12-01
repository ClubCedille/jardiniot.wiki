## Serveur
Le serveur peut être n'importe quel ordinateur sur lequel on peut faire fonctionner du Python. Il faut aussi qu'il soit capable de se connecter sur un réseau. On pourra accéder à ce serveur afin de modifier nos préférences et connaître l'état de notre ou nos plantes. 

Le serveur Python sera fait en utilisant Pyramid. On prévoit suivre l'architecture MVC. 

## Accès aux contrôles
Il y a un interface d'accès pour envoyer des commandes au serveur. On se connecte sur le serveur, on peut utiliser un formulaire pour modifier nos préférences qui seront écrites dans des fichiers de configuration. Chaque fichier de configuration porte le nom de la propriété et il contient la valeur de celle-ci. 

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