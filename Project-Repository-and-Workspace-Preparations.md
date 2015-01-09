Go back: [Prerequisites](https://github.com/ERNICommunity/arduino-blink/wiki/Prerequisites) - Proceed to the next step: [Application Design](https://github.com/ERNICommunity/arduino-blink/wiki/Application-Design)
***

# Create your own Clone of the Example in Github
Log into https://github.com and browse to https://github.com/ERNICommunity/arduino-blink.

Click on the Fork button to create your own clone:

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/01_arduino-blink_clone_from_github_arduino-blink_template.png)

Select your own account in the pop-up window:

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/02_clone_arduino-blink_template-select_target_account.png)

# Clone your Project Repository to your Disk
Change into your own repository:

`https://github.com/<your-account-name>/arduino-blink`

## Select SSH
On the right hand side select SSH as the Git URL format to be used:

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/03_arduino-blink_clone_from_github_own_account_with_TortoiseGit-select_SSH.png)

## Copy the Git URL into Clipboard:

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/04_arduino-blink_clone_from_github_own_account_with_TortoiseGit-copy_URL.png)

## Clone with TortoiseGit or Git shell
On your PC create the following folder:

`C:\git\arduino-projects`

In this folder, use the following command...

`git clone --recursive git@github.com:<your-account-name>/arduino-blink.git C:\git\arduino-projects\arduino-blink`

... or use TortoiseGit to clone:

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/05_arduino-blink-clone_from_github_own_account_with_TortoiseGit.png)

In the _URL_ field paste the copied URL (`git@github.com:<your-account-name>/arduino-blink.git`)

Tick the _Recursive_ box (only on projects that use submodules, like this one)

In the _Load PuTTY key_ field, select the private key file you saved before

# Workspace Preparations
After cloning, run the following batch:

`C:\git\arduino-projects\arduino-blink\prepare-workspace.bat`

This downloads and installs all needed tools to build this and work on this project using Eclipse CDT together with the Eclipse Arduino Plugin, unless the tools are already installed at the following locations:

* Arduino IDE Version 1.5.6-rc2:
  
  `C:\git\arduino-projects\Tools\arduino_revs\arduino-1.5.6-r2`
* Eclipse Arduino Workbench Version 2014-12-28_02-06-00:
  
  `C:\git\arduino-projects\Tools\eclipseArduino_revs\win64.2014-12-28_02-06-00\eclipseArduino`

Don’t get discouraged by an error message popping up potentially, just click OK and ignore it. This is not sorted out yet, but hopefully will be fixed soon.

Run the Eclipse Arduino Workbench with this batch:

`C:\git\arduino-projects\arduino-blink\eclipseArduino.bat`

In the Eclipse Arduino Workbench select the arduino_blink entry in the Project Explorer (on the left-hand side) and press the Verify button, this compiles the project. 

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/select_proj_and_press_verify.png)

# Run your code on your Arduino board!

## Installing USB driver
Connect your Arduino board with USB to your computer.

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/deviceManager.png)

If the necessary driver is installed, your device manager identifies the board like in the picture above as Arduino Mega 2560 (COMXX). Otherwise you have to install the appropriate usb driver, stored at:

`C:\git\arduino-projects\arduino-blink\tools\arduino\drivers`

For 64Bit: dpinst-amd64.exe or dpinst-x86.exe for a 32Bit OS.

## Edit project properties
With the information of the used COM-Port edit your Arduino project properties. (Project->Properties->Arduino)

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/arduinoProjectProperties.png)

Afterwards its necessary to recompile your project with the Verify-Button

## Setup Serial monitor view
At the bottom of your IDE you should already have a Serial monitor view. Otherwise add it with Window->Show View->Others...->Arduino->Serial monitor view

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/serialMonitorView.PNG)

Click on the green plus symbol on the right hand side of the Serial monitor view, to connect it with your Arduino serial port. Configure it with your COM-Port and a baudrate of 115200.

![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/serialMonitorSettings.PNG)

## Upload Sketch 
For installing your compiled project to your Arduino board, click on the Button "Upload Sketch".
 
![](https://github.com/ERNICommunity/arduino-blink/wiki/pictures/uploadSketch.png)

If the following (or similar) console output is shown, the upload was successful!

    avrdude: verifying ...
    avrdude: 678 bytes of flash verified
    
    avrdude done.  Thank you.
    
    C:/git/arduino-projects/arduino-blink/tools/arduino/hardware/tools/avr/bin/avrdude finished

***
Go to [Top](https://github.com/ERNICommunity/arduino-blink/wiki/Project-Repository-and-Workspace-Preparations) - Go back: [Prerequisites](https://github.com/ERNICommunity/arduino-blink/wiki/Prerequisites) - Proceed to the next step: [Application Design](https://github.com/ERNICommunity/arduino-blink/wiki/Application-Design)
