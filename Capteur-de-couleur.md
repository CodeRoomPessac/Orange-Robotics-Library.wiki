# Capteur de Couleur #
### *Grove - I2C Color Sensor* ###

[[/images/capteur_couleur/capteur_couleur.jpg|capteur couleur]]

### Fonction ###

Ce module peut être utilisé pour détecter la couleur de la source lumineuse ou la couleur des objets. Lorsqu'il est utilisé pour détecter la couleur de la source de lumière, le commutateur de led doit être éteint et la source de lumière doit faire briller le capteur directement. Lorsqu'il est utilisé pour détecter la couleur des objets, le voyant doit être allumé (à l’aide du petit interrupteur).

*Dans le cadre de la Robocup, il servira à capter la couleur verte présente dans certains virages du suivi de ligne (Rescue Line). Il ne sert pas pour la Rescue Maze.*

### Spécifications ###

- VCC : 3.3 - 6.0 V
- Vitesse I2C : 400 kHz
- Sortie numérique 16 bits avec I2C
- L'entrée SYNC synchronise le cycle d'intégration avec les sources de lumière modulées
- Plage de température de fonctionnement -40°C à 85°C
- Fonction d'interruption programmable avec les paramètres de seuil supérieur et inférieur définis par l'utilisateur
- Conforme RoHS
- Taille carte : 2x4cm
- Interface : tête d’épingle de pas de 2mm

### Utilisation ###

Brancher le capteur sur le shield Grove, sur un port I2C.

> **Attention !** Les capteurs de couleurs ont tous la même adresse I2C, qui est impossible à changer. L'Arduino ne possédant qu'un seul bus I2C, il est donc impossible de brancher directement plusieurs capteurs de couleur à la carte. Pour pouvoir faire cela il faut utiliser un [multiplexeur I2C](https://github.com/CodeRoomPessac/OF_robotics_lib/wiki/Multiplexeur-I2C).
> 
### Création des blocs mBlock ###

	
		[
			"w",
			"Initialisation capteur couleur",
			"Initialisation capteur couleur",
			"8",
			{
				"setup":"",
				"inc":"#include \"capteur_couleur.h\"\n",
				"def":"Adafruit_TCS34725 color_sensor = Adafruit_TCS34725(TCS34725_INTEGRATIONTIME_50MS, TCS34725_GAIN_4X);\nbyte gammatable[256];\n",
				"work":"color_sensor.begin();\n",
				"loop":""
			}
		],

 - **inc :** On inclue la librairie `capteur_couleur.h`
 - **def :** On défini un objet de la classe `Adafruit_TCS34725`
 - **work :** On appelle la méthode `begin()` de l'objet `Adafruit_TCS34725` afin d'initialiser le capteur

		[
			"r",
			"Valeur ROUGE du capteur de couleur",
			"Valeur ROUGE du capteur de couleur",
			{
				"setup":"\n
						for (int i=0; i<256; i++) 
						{
							float x = i;
							x /= 255;
							x = pow(x, 2.5);
							x *= 255; 
							gammatable[i] = x;
						}\n",
				"inc":"",
				"def":"",
				"work":"color_sensor.RedValue(gammatable)",
				"loop":""
			}
		],

 - **setup :** On définit un tableau qui va nous permettre de transformer les valeurs récupérées par le capteur en valeurs RGB utilisables
 - **work :** On utilise la méthode `RedValue(byte gammatable)` afin de récupérer la composante rouge de la valeur RGB renvoyée par le capteur. On fait la même choses pour le vert et le bleu en remplaçant cette méthode par la méthode `GreenValue(byte gammatable)` ou `BlueValue(byte gammatable)`


### Utilisation des blocs mBlock ###

On obtient donc dans mBlock les blocs suivant :

[[/images/capteur_couleur/capteur_couleur_bloc.jpg|capteur couleur bloc]]

Ce qui nous permet de réaliser le petit programme suivant :

[[/images/capteur_couleur/capteur_couleur_exemple.jpg|capteur couleur exemple]]

Dans cet exemple on n'utilise qu'un seul capteur. On modifie la couleur du fond de l'écran LCD selon la couleur que voit le capteur, ainsi il est sensé prendre la couleur de l'objet visé.