# 1 - Charger le programme

## Prérequis

Pour pouvoir charger correctement le programme, vous aurez besoin du matériel suivant :
* Visual Studio Code 
* PlatformIO IDE
* Un câble USB Micro B
* Votre main Hackberry complètement assemblée 

## Installer PlatformIO

Pour charger le programme dans la main Hackberry, vous devez d'abord télécharger [Visual Studio Code](https://code.visualstudio.com/) 

Une fois installé , vous pouvez télécharger [PlatformIO](https://platformio.org/) extension : 

1. Ouvrez Visual Studio Code
2. Cliquez sur  "Extension(Ctrl + Shift + X)
3. Dans la barre de recherche, cherchez « PlatformIO ».PlatformIO devrait apparaître dans les premiers résultats. 
4. Cliquez sur "Install".
5. QUand l'installation est finie, cliquez sur "reload" ou fermez/réouvrez Visual Studio Code.

## Charger votre main avec PlatformIO

### Récupérez les fichiers

Téléchargez mon github ou clonez le répertoire depuis un terminal :
```sh
git clone https://github.com/Thomas-Broussard/hackberry-enableFrance.git
```

### Charger les fichiers dans votre mainUpload the files on your hand 

1. On Visual Studio code, click on <i>File > Open Folder...  (Ctrl+K Ctrl+O)</i>

2. Select folder <i><b>hackberry-enableFrance/_main_program/</b></i>

3. Click on Build to compile the code

4. Plug your device (Hackberry Hand or Arduino Nano)

5. Click on Upload to load program on the device

![Product Name Screen Shot](https://docs.platformio.org/en/latest/_images/platformio-ide-vscode-build-project.png)

_For more details, please refer to the [PlatformIO Documentation](https://docs.platformio.org/en/latest/ide/vscode.html)_


# 2 - Buttons operation

Hackberry Hand has four operational Buttons on the top : 

![Hackberry_Hand_Buttons](https://user-images.githubusercontent.com/26286587/59158589-608f4e80-8abc-11e9-93fe-0b9df7710dcb.png)

They each have two possible behaviors, depending on the type of operation performed on them:
* Short press ( < 1 second)
* Long press ( > 5 seconds)

### Lock Fingers

Short press **Button 4** to block or unblock the movement of the last three fingers (middle, ring and ear)

### Thumb Move

Short press **Button 3** to open or close the thumb


### Sensor Calibration

Long press **Button 1** to start the **Sensor Calibration Mode**

Once started, the user must generate a muscular activity on the sensor for 10 seconds (make the movements necessary to open and close his prosthesis in particular).

After 10 seconds, the sensor will be calibrated and the hand will resume normal operation.

### Servomotors Calibration

Long press **Button 2** to start the **Servomotors Calibration Mode**

Once started, the user will have to use buttons 1,2 and 3 to define the stop positions of each of the motors.

In this mode, the button control is changed:
* Button 1 pressed : close the finger(s)
* Button 2 pressed : Validate and save the current position of the finger(s)
* Button 3 pressed : open the finger(s)

For each servomotor, the user will have to:
1. Place the finger(s) concerned in the open position
2. Validate
3. Place the finger(s) concerned in the closed position
4. Validate

Calibration order of the servomotors:
1. Thumb
2. Index
3. The other fingers (middle, ring and ear)

Once all stops have been defined, the hand will resume normal operation.
