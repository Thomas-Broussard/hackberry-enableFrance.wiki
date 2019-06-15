## Prerequisites

To be able to correctly load the program, you will need the following equipment:
* Visual Studio Code 
* PlatformIO IDE
* Micro B usb cable
* Your hackberry hand, fully assembled

## Install PlatformIO

To program your Hackberry hand, you'll need to download [Visual Studio Code](https://code.visualstudio.com/) 

Once installed, you need to download [PlatformIO](https://platformio.org/) extension : 

1. Open Visual Studio Code
2. Click on the "Extension button" (Ctrl + Shift + X)
3. In the Extensions:MartketPlace, search for « PlatformIO ».The PlatformIO IDE will appears. 
4. Click on "Install".
5. When installation is finished, click on "reload" or close/reopen Visual Studio Code.

## Flash your hand with PlatformIO

### Get the files

Clone the repository
```sh
git clone https://github.com/Thomas-Broussard/hackberry-enableFrance.git
```

### Upload the files on your hand 

1. On Visual Studio code, click on <i>File > Open Folder...  (Ctrl+K Ctrl+O)</i>

2. Select folder <i><b>hackberry-enableFrance/_main_program/</b></i>


3. Open the file <i><b>src/main.cpp/</b></i>

4. Replace line 67 ( <i><b>hackberry.init();</i> ) by : 
* For a left hand : <i><b>hackberry.init(RIGHT_HAND,TYPE_IR_SENSOR);</b></i>
* For a right hand : <i><b>hackberry.init(LEFT_HAND,TYPE_IR_SENSOR);</b></i>

5. Click on Build to compile the code

6. Plug your device (Hackberry Hand or Arduino Nano)

7. Click on Upload to load program on the device

![Product Name Screen Shot](https://docs.platformio.org/en/latest/_images/platformio-ide-vscode-build-project.png)

_For more details, please refer to the [PlatformIO Documentation](https://docs.platformio.org/en/latest/ide/vscode.html)_
