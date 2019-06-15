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
5. Quand l'installation est finie, cliquez sur "reload" ou fermez/réouvrez Visual Studio Code.

## Charger votre main avec PlatformIO

### Récupérez les fichiers

Téléchargez mon github ou clonez le répertoire depuis un terminal :
```sh
git clone https://github.com/Thomas-Broussard/hackberry-enableFrance.git
```

### Charger les fichiers dans votre main

1. Dans Visual Studio code, cliquez sur <i>File > Open Folder...  (Ctrl+K Ctrl+O)</i>

2. Choisissez le dossier <i><b>hackberry-enableFrance/_main_program/</b></i>

3. Ouvrez le fichier <i><b>src/main.cpp/</b></i>

4. Remplacez la ligne 67 ( <i><b>hackberry.init();</i> ) par : 
* Si vous voulez une main gauche : <i><b>hackberry.init(RIGHT_HAND,TYPE_IR_SENSOR);</b></i>
* Si vous voulez une main droite : <i><b>hackberry.init(LEFT_HAND,TYPE_IR_SENSOR);</b></i>

5. Cliquez sur "Build" pour compiler le programme

6. Branchez votre main à votre PC grâce au câble USB

7. Cliquez sur "Upload" pour charger le programme dans l'appareil![Product Name Screen Shot](https://docs.platformio.org/en/latest/_images/platformio-ide-vscode-build-project.png)

_Pour plus de détails, référez vous à la [Documentation PlatformIO](https://docs.platformio.org/en/latest/ide/vscode.html)_
