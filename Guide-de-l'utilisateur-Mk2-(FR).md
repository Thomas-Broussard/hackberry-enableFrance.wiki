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


# 2 - Fonctionnement des boutons
La main Hackberry dispose de 4 boutons sur le dessus :

![Hackberry_Hand_Buttons](https://user-images.githubusercontent.com/26286587/59158589-608f4e80-8abc-11e9-93fe-0b9df7710dcb.png)

Ils ont chacun deux modes de fonctionnement possible, selon l'appui que vous effectuez dessus :
* Appui court ( < 1 seconde)
* Appui long ( > 5 secondes)

### Bloquer les doigts

Faire un appui court sur le **Bouton 4** pour bloquer/débloquer le mouvement des trois derniers doigts (majeur, annulaire, auriculaire)

### Déplacer le pouce

Faire un appui court sur le **Bouton 3** pour ouvrir ou fermer le pouce

### Etalonnage du Capteur

Faites un appui long sur le **Bouton 1** pour démarrer le **Mode Etalonnage du Capteur**

Une fois démarré, l'utilisateur devra générer une activité musculaire pendant 10 secondes (en particulier, faire des mouvements pour ouvrir ou fermer les doigts de l'appareil)
Après les 10 secondes, le capteur sera étalonné et la main va reprendre son fonctionnement normal.

### Etalonnage des Servomoteurs

Faites un appui long sur le **Bouton 2** pour démarrer le **Mode Etalonnage des Servomoteurs**

Une fois démarré, l'utilisateur devra utiliser les boutons 1,2 et 3 pour définir les positions de butée de chaque servomoteur.
Dans ce mode, le fonctionnement des boutons est donc modifié :

* Appui sur le bouton 1 : ouvre le(s) doigt(s)
* Appui sur le bouton 2 : Valider et sauvegarder la position du/des doigt(s) comme position de butée
* Appui sur le bouton 3 : ferme le(s) doigt(s)

Pour chaque servomoteurs, l'utilisateur devra donc :
1. Place le(s) doigt(s) correspondant(s) en position ouverte
2. Valider
3. Place le(s) doigt(s) correspondant(s) en position fermée
4. Valider

Ordre d'étalonnage des servomoteurs : 
1. Pouce
2. Index
3. Les trois autres doigts (majeur,annulaire, auriculaire)

Une fois que toutes les positions de butée sont définies, la main va reprendre son fonctionnement normal.


### Changer le sens de rotation des moteurs

Faites un appui long sur le **Bouton 4** pour inverser le sens de rotation des moteurs.