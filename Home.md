Welcome to the arduino-blink wiki!

Proceed to the next step: [Project Repository and Workspace Preparations](https://github.com/ERNICommunity/arduino-blink/wiki/Project-Repository-and-Workspace-Preparations)
***

# Introduction
## Scope
This Wiki is a tutorial and this will help you as an attendee of the ERNI Community Hack Session events to be able to get working on the Lintilla.Embedded project. 

You will learn how to 
* install the tools
* use the tools 
* create responsive event driven embedded applications based on the Arduino platform
* get in touch with embedded C++ programming

## Purpose
While following this tutorial, you will create a blinking LED application on the Arduino using the Timer library component. Later on, you will make the blink interval controllable over the serial interface. This tutorial shall demonstrate the event driven approach in an embedded application and you will learn, how to create reactive systems doing several things in parallel using the _ERNI Community Arduino Timer_ [library](https://github.com/dniklaus/arduino-utils-timer).

## Prerequisites

### Java Runtime
You have to have installed Java JRE 1.7 in order to get the Eclipse workbench (Luna) running.

### Git revision control system
In order to coordinate collaboration and source code versioning we will use Git as the revision control system. For this, we have to install a Git client. Let's choose TortoiseGit. 

Follow these steps to install it:

1. Download and run the Windows Shell extension TortoiseGit installer (as Administrator) from here: _TortoiseGit-1.8.7.0-32bit.msi_ [http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-32bit.msi](http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-32bit.msi) or 64bit version: _TortoiseGit-1.8.7.0-64bit.msi_ [http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-64bit.msi](http://download.tortoisegit.org/tgit/1.8.7.0/TortoiseGit-1.8.7.0-64bit.msi)

   1. Keep the pre-selected SSH Client setting TortoiseGitPLink
   2. Keep the pre-selected features settings
   3. Keep the install location C:\Program Files\TortoiseGit


2. Download and run the Git command line environment installer (as Administrator) to be found here: Git-1.9.0-preview20140217.exe [http://msysgit.googlecode.com/files/Git-1.9.0-preview20140217.exe]

   1. Keep the pre-selected target path `C:\Program Files\Git` (or on 64bit system: `C:\Program Files (x86)\Git`)
   2. Change the pre-selected component _Windows Explorer integration_ to _Advanced context menu (git-cheetah plugin)_
   3. Change the pre-selected PATH environment setting to _Run Git from the Windows Command Prompt_
   4. Change the pre-selected SSH executable setting to _Use (Tortoise)Plink_ and browse to the program here: `C:\Program Files\TortoiseGit\bin\TortoisePlink.exe`
   5. Keep the pre-selected line ending conversion setting _Checkout Windows-style, commit Unix-style line endings_

### SSH Key Generation
In order to get access to the git repositories, any user has to have a SSH-RSA key pair. The public key has to be installed on the git server, the private key must be safely kept on any local host where the git repositories have to be accessed from. The private key can only be used with a secret passphrase, which only the owner will now. The SSH key pair can be used for all SSH based services where key based authentication is supported and/or required, so you only have to generate a key pair once.

Follow GitHub guide to [generating SSH keys](https://help.github.com/articles/generating-ssh-keys) or troubleshoot [common SSH Problems](https://help.github.com/ssh-issues/).

Alternatively, the SSH key pair can also be generated for instance by PuTTYgen.

This tool can be downloded from: http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html

This tool doesn't need an extra installation, just run the exe.

Remark: its important to know, that the public key content (see "Public key for pasting into OpenSSH authorized_keys file" above) is located on one single line!

This line has to have the following format: ssh-rsa _base64-content_ you@somehost

### Github account
Create an account on https://github.com
* install your public ssh key into this account
* send an e-mail to [dieter.niklaus@erni.ch](mailto:dieter.niklaus@erni.ch?subject="Lintilla Github Account") with your github.com user name
* you receive a confirmation as soon as the user name has been added to the lintilla.embedded contributors list



***
Got to [Top](https://github.com/ERNICommunity/arduino-blink/wiki) of this page.

Proceed to the next step: [Project Repository and Workspace Preparations](https://github.com/ERNICommunity/arduino-blink/wiki/Project-Repository-and-Workspace-Preparations)