# But

Dans le tutoriel précédant, on a vu qu'on pouvait envoyer du texte clair à un fureteur à partir du ESP8266. Ceci permet d'envoyer du HTML afin de faire des pages web. 

La navigation entre pages web reste un défi. On devra trouver comment faire et on devra écrire notre propre serveur web sur le ESP8266 si on veut en venir là. Il se peut que ce soit impossible, il faut donc faire plus de recherche. 

# Code temporaire

Il a commencé à être programmé, cependant on rencontre un problème. Quand on imprime du texte au Serial Monitor avec notre code, une partie peut en être coupé, ce qui fait que les informations ne sont pas toutes montrées. Il est impossible de savoir si le Arduino reçoit bien tout les infos qui lui sont envoyés sous forme de texte. 

Ceci n'est que du code temporaire. Il permet de se connecter au réseau de Cedille et donne les infos sur les connexions qui sont établis en se connectant à l'IP du ESP8266. 

```
const char* ssid = "CedilleNetwork";
const char* password = "Club@CED1LLE:)";

// Permet de laisser le temps à une commande de s'executer
// i est le nombre de 100ms qu'on lui donne
void readwrite(int i) 
{
  int c = 0;
    while (c < i) 
    {
      while (Serial.available()) 
      {
        Serial3.write(Serial.read());
      }
    
      while (Serial3.available()) 
      {
        Serial.write(Serial3.read());
      }
    c++;
    delay(100);
  }
}

void setup() {
  // put your setup code here, to run once:
  Serial.begin(115200);
  Serial3.begin(115200);
  delay(1000);

  Serial.println("Utilisez 'Both NL & CR pour les retours de ligne.");

  // println == write("/r/n")
  Serial3.println("AT");
  readwrite(10);
  
  Serial3.println("AT+CWJAP=\"CedilleNetwork\",\"Club@CED1LLE:)\"");
  readwrite(60);
  
  Serial3.println("AT+CIPMUX=1");
  readwrite(20);

  Serial3.println("AT+CIPSERVER=1,8080");
  readwrite(20);

  Serial3.println("AT+CIPSTO=300");
  readwrite(20);

  Serial3.println("AT+CIFSR");
  readwrite(50);
}

void loop() {
  // put your main code here, to run repeatedly:

  Serial3.println("AT+CIPSTATUS");
  readwrite(30);
}
```