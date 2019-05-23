# Ecran RGB #
### *Grove - LCD RGB Backlight* ###

[[/images/lcd/lcd.jpg|lcd]]

### Fonction ###

Ce écran Grove vous permet de régler la couleur de votre choix en fond d'écran via l'interface simple et concise. Il communique en I2C avec votre microcontrôleur. Ainsi, le nombre de broches nécessaires à l'échange de données et au contrôle du rétroéclairage passe de ~10 à 2, ce qui libère les entrées-sorties pour d'autres tâches difficiles. De plus, le rétroéclairage RGB de cet écran prend en charge les caractères définis par l'utilisateur.

### Spécifications ###

- Alimentation : 5V
- Consommation : <60mA
- CGROM 	10880 bit
- CGRAM 	64x8 bit
- LCD I2C Address 	0X3E
- RGB I2C Address 	0X62

### Utilisation ###

Brancher l'écran sur le shield Grove, sur une entrée I2C.

[[/images/lcd/lcd_connect.jpg|lcd connect]]

### Création des blocs mBlock ###

Ce n'est pas un bloc qui va renvoyer une valeur, il est donc normal de n'avoir que des blocs en écriture ("w" comme write).
	
		[
			"w",
			"Change la couleur du fond d'écran : R %n, V : %n, B : %n",
			"Change la couleur du fond d'écran",
			"0",
			"0",
			"127",
			{
				"setup":"lcd.begin(16, 2);\n",
				"inc":"#include \"rgb_lcd.h\"\n",
				"def":"rgb_lcd lcd;\n",
				"work":"lcd.setRGB({0}, {1}, {2});\n",
				"loop":""
			}
		],

 - **inc :** On inclue la librairie `rgb_lcd.h`
 - **def :** On défini un objet de la classe `rgb_lcd`
 - **setup :** On appelle la méthode `begin(uint8_t colonnes, uint8_t lignes)` de l'objet `rgb_lcd` afin d'initialiser l'écran
 - **work :** On utilise la méthode `setRGB(uint8_t Rouge, uint8_t Vert, uint8_t Bleu)` afin de définir la couleur du fond d'écran

		[
			"w",
			"Écrit sur l'écran %s sur la ligne %n dans la colonne %n",
			"Écrit sur l'écran",
			"texte",
			"0",
			"0",
			{
				"setup":"lcd.begin(16, 2);\n",
				"inc":"#include \"rgb_lcd.h\"\n",
				"def":"rgb_lcd lcd;\n",
				"work":"lcd.setCursor({2}, {1});\nlcd.print({0});\n",
				"loop":""
			}
		],


 - **inc :** On inclue la librairie `rgb_lcd.h`
 - **def :** On défini un objet de la classe `rgb_lcd`
 - **setup :** On appelle la méthode `begin(uint8_t colonnes, uint8_t lignes)` de l'objet `rgb_lcd` afin d'initialiser l'écran
 - **work :** On utilise la méthode `setCursor(uint8_t colonne, uint8_t ligne)` afin de placer le curseur là où on le souhaite sur l'écran

		[
			"w",
			"Efface l'écran",
			"Efface l'écran",
			{
				"setup":"lcd.begin(16, 2);\n",
				"inc":"#include \"rgb_lcd.h\"\n",
				"def":"rgb_lcd lcd;\n",
				"work":"lcd.clear();\n",
				"loop":""
			}
		],


 - **inc :** On inclue la librairie `rgb_lcd.h`
 - **def :** On défini un objet `rgb_lcd`
 - **setup :** On appelle la méthode `begin(uint8_t colonnes, uint8_t lignes)` de l'objet `rgb_lcd` afin d'initialiser l'écran
 - **work :** On utilise la méthode `clear()` afin d'effacer l'écran (pour mettre à jour le texte que l'on veut écrire dessus par exemple)

### Utilisation des blocs mBlock ###

On obtient donc dans mBlock les blocs suivant :

[[/images/lcd/lcd_blocs.PNG|lcd blocs]]

Ce qui nous permet de réaliser le petit programme suivant :

[[/images/lcd/lcd_exemple.PNG|lcd exemple]]

On affiche sur l'écran LCD le texte souhaité à la ligne et dans la colonne voulue, avec un fond d'écran de la couleur choisie.
> **Attention !** La numérotation des lignes et des colonnes commence à 0 ! Ainsi, si on veut écrire sur la première ligne de la première colonne, on doit choisir '0' et '0'. A l'inverse si on veut écrire sur la deuxième ligne on doit écrire '1' et '0', etc.