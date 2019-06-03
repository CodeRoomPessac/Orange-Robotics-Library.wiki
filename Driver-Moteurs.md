# Driver Moteurs #
### *Grove - I2C Motor Driver V1.3* ###

[[/images/moteur/driver_moteur.jpg|driver moteur]]

### Fonction ###

Le driver de moteur Grove peut contrôler directement un moteur pas à pas ou un moteur à courant continu. Son cœur est une puce driver pont en H à deux canaux (L298N）qui peut gérer un courant jusqu'à 2A par canal, contrôlé par un Atmel ATmega8L qui gère la communication I2C avec des plateformes telles que Arduino. Les deux moteurs peuvent être contrôlés simultanément tout en étant réglés sur une vitesse et une direction différentes. Il peut alimenter deux moteurs à courant continu à balais ou un moteur pas à pas biphasé à 4 fils. Il nécessite une alimentation de 6V à 15V pour alimenter le moteur et dispose d'un régulateur de tension intégré de 5V qui peut alimenter le bus I2C et l'Arduino (sélectionnable par cavalier). Toutes les lignes de commande sont protégées par des diodes contre la force contre-électromotrice.

*Dans le cadre de la Robocup, ce driver va permettre de commander les micromoteurs qui sont connectés aux roues pour faire avancer le véhicule.*

### Spécifications ###

- Working Voltage : 6-15 VDC
- Max Output Current per channel : 0.5 A
- Maximum Total current : 1.0 A
- Input/output voltage on I2C bus : 5 V
- Communication protocol : I2C

### Utilisation ###

Il faut tout d'abord définir l'adresse du driver de moteur I2C Grove. Pour cela, utilisez le sélecteur qui se trouve sur la carte. Ensuite, conservez dans le programme la même configuration d'adresse que celle du driver de moteur I2C. L'adresse par défaut dans le programme est 0x0f.

[[/images/moteur/driver_moteur_adresse.jpg|driver adresse]]

Branchez ensuite le driver sur le shield Grove, sur un port I2C.

[[/images/moteur/driver_moteur_connect.jpg|connect driver moteur]]

> Attention ! Il se peut que la carte ne prenne pas directement la bonne adresse dans le cas où vous utilisiez 2 cartes avec 2 adresses différentes. Assurez-vous de redémarrer la carte en appuyant sur le bouton reset sur celle-ci une fois le robot allumé, afin de l'initialiser avec la bonne adresse.

### Création des blocs mBlock ###

	[
		"w",
		"Change la vitesse du moteur %d.moteurs à l'adresse %s à %n \%",
		"set motor speed",
		"1",
		"0x0f",
		"70",
		{
			"setup":"my_driver_motor_{1}.begin({1});\n",
			"inc":"\n#include \"moteur.h\"\n",
			"def":"I2CMotorDriver my_driver_motor_{1};\n",
			"work":"my_driver_motor_{1}.speed({0}, {2});\n",
			"loop":""
		}
	],

 - **inc :** On inclue la librairie `moteur.h`
 - **def :** On défini un objet de la classe `I2CMotorDriver`
 - **setup :** On appelle la méthode `begin(unsigned char i2c_add)` de l'objet `I2CMotorDriver` afin d'initialiser le driver moteur à l'adresse donnée
 - **work :** On appelle la méthode `speed(unsigned char motor_id, int _speed)` de l'objet `Adafruit_TCS34725` afin de définir la vitesse du moteur choisi

		[
			"w",
			"Stop le moteur %d.moteurs à l'adresse %s",
			"stop motor speed",
			"1",
			"0x0f",
			{
				"setup":"my_driver_motor_{1}.begin({1});\n",
				"inc":"\n#include \"moteur.h\"\n",
				"def":"I2CMotorDriver my_driver_motor_{1};\n",
				"work":"my_driver_motor_{1}.stop({0});\n",
				"loop":""
			}
		]

 - **inc :** On inclue la librairie `moteur.h`
 - **def :** On défini un objet de la classe `I2CMotorDriver`
 - **setup :** On appelle la méthode `begin(unsigned char i2c_add)` de l'objet `I2CMotorDriver` afin d'initialiser le driver moteur à l'adresse donnée
 - **work :** On appelle la méthode `stopunsigned char motor_id)` de l'objet `Adafruit_TCS34725` afin d'arrêter le moteur choisi

### Utilisation des blocs mBlock ###

On obtient donc dans mBlock les blocs suivants :

[[/images/moteur/driver_moteur_blocs.PNG|blocs driver moteur]]

Ce qui nous permet de réaliser le petit programme suivant :

[[/images/moteur/driver_moteur_exemple.PNG|exemple driver moteur]]

Dans cet exemple, on fait tourner les moteurs dans un sens à 70% de la vitesse maximale pendant 1 seconde, puis on les fait tourner dans le sens inverse à la même vitesse pendant 1 seconde, puis on arrête les moteurs pendant 1 seconde.