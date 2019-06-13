### Pourquoi XLoader ?
Xloader est un utilitaire permettant de flasher un microcontrôleur de la famille Arduino à partir d'un fichier .hex

Il vous permettra de charger rapidement le dernier logiciel stable dans votre main Hackberry.

### Flasher la carte

1. Exécuter le fichier **_utilities/Xloader/Xloader.exe_**. La fenêtre XLoader s'ouvre :

![image1](https://user-images.githubusercontent.com/26286587/59448174-e4bb3c00-8e04-11e9-842a-49d434ada5df.png)

2. Sélectionner le fichier à flasher, dans le répertoire **_hex_files/_**

![image2](https://user-images.githubusercontent.com/26286587/59447896-6068b900-8e04-11e9-91d2-6cda80b670f5.png)

_Choisissez le fichier correspondant à la main que vous souhaitez réaliser (**right_hand** pour une **main droite**, **left_hand** pour une **main gauche**)_


3. Renseigner ensuite les paramètres suivants : 
* Device : **Duelmilanove/Nano(ATmega328)**
* COM port : le port COM sur lequel votre carte est branchée (ici, COM4)
* Baud rate : **57600**

![image3](https://user-images.githubusercontent.com/26286587/59448299-20ee9c80-8e05-11e9-9782-aec88c4c1b5c.png)

4. Cliquer sur **Upload** pour flasher votre carte puis patienter

![image4](https://user-images.githubusercontent.com/26286587/59448480-7e82e900-8e05-11e9-9363-9ef9e5189862.png)

5. Votre carte est maintenant flashée !

![image5](https://user-images.githubusercontent.com/26286587/59448538-affbb480-8e05-11e9-82ab-b324e5411535.png)




