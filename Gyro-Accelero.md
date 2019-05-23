# Accéléromètre & Gyromètre #
### *Grove - 6-Axis Accelerometer&Gyroscope* ###

[[/images/gyro_accelero/gyro_accelero.jpg|gyro accelero]]

Ce tout petit module accéléromètre compatible Grove offre 6 axes de mesure (Accélération linéaire et vitesse angulaire) dont vous pourrez déterminer les degrés de sensibilité, pour l’accéléromètre comme le gyroscope.
Très précis, l’accéléromètre Grove n’en est pas moins extrêmement économe avec sa puce numérique LSM6DS3 de STMicroelectronics.

*Dans le cadre de la Robocup, ce module pourra être utilisé pour savoir si le robot se situe sur une rampe et ainsi y adapter son allure (Rescue Line ou Maze).*

### Spécifications ###

- Tension d’alimentation analogique : 5 V/3.3 Vcc
- Consommation : 0.9 mA en mode Combo normal, 1.25 mA en mode Combo haute- performance (jusqu’à 1.6 kHz)
- Plage de mesure de l’accélération linéaire : ±2/±4/±8/±16 g
- Plage de mesure de la vitesse angulaire : ±125, ±245, ±500, ±1000, ±2000 dps
- Sensibilité à l’accélération linéaire : 0.061(FS = ±2), 0.122(FS = ±4), 0.244(FS = ±8), 0.488(FS = ±16) mg/LSB
- Sensibilité à la vitesse angulaire : 4.375(FS = ±125), 8.75(FS = ±245), 17.50(FS = ±500), 35(FS = ±1000), 70(FS = ±2000)
- Connecteur Grove avec connexion I2C
- Poids: 8g
- Dimensions: 140mm x 85mm x 10.3mm
- Interface SPI complémentaire

### Utilisation ###

Brancher le capteur sur le shield Grove, sur un port I2C.

[[/images/gyro_accelero/gyro_accelero_connect.jpg|gyro accelero connect]]

### Création des blocs mBlock ###

	[
		"r",
		"Imu %d.imu",
		"read IMU",
		"Accelero X",
		{
			"setup":" myIMU.begin();\n",
			"inc":"\n#include \"gyro_accelero.h\"\n",
			"def":"LSM6DS3 myIMU( 0x6A );\n ",
			"work":"myIMU.mblocCall({0})",
			"loop":""
		}
	],

C'est un capteur, il est donc normal de n'avoir qu'un bloc en lecture ("r" comme read).

 - **inc :** On inclue la librairie `gyro_accelero.h`
 - **def :** On défini un objet `LSM6DS3` à l'adresse I2C du composant (0x6A)
 - **setup :** On appelle la méthode `begin()` de l'objet `LSM6DS3` afin d'initialiser le composant
 - **work :** On utilise la méthode `mblocCall(int input)` qui permet de choisir la méthode qu'on veut appeler et ainsi la valeur que va retourner le bloc. On peut choisir entre 8 méthodes différentes :

	- 1 : `readFloatAccelX()` -> Accélération linéaire selon X
	- 2 : `readFloatAccelY()` -> Accélération linéaire selon Y
	- 3 : `readFloatAccelZ()` -> Accélération linéaire selon Z
	- 4 : `readFloatGyroX()` -> Vitesse angulaire selon X
	- 5 : `readFloatGyroY()` -> Vitesse angulaire selon Y
	- 6 : `readFloatGyroZ()` -> Vitesse angulaire selon Z
	- 7 : `readTempC()` -> Temperature en °C
	- 8 : `readTempF()` -> Temperature en °F

### Utilisation des blocs mBlock ###

On obtient donc dans mBlock le bloc suivant :

[[/images/gyro_accelero/gyro_accelero_bloc.jpg|gyro accelero bloc]]

Ce qui nous permet de réaliser le petit programme suivant :

[[/images/gyro_accelero/gyro_accelero_exemple.PNG|gyro accelero exemple]]

Dans cet on affiche sur l'écran LCD la valeur de l'accélération en X sur la première ligne, et la valeur de la vitesse angulaire en X sur la seconde.