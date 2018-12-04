# How to build Spectrecoin on Windows

In the following a short description how to build Spectrecoin on Windows 10

## Preparing build system

The following applications and tools must be installed, preferably on default path:

### Visual Studio 2017
* Download and install community edition of [Microsoft Visual Studio 2017](https://visualstudio.microsoft.com/downloads/)
* Via Windows Start menu choose *Visual Studio Installer*, modify your installation
  and choose the following components to install:
  ![Visual Studio installer components](images/VSInstallerComponents.png)


### Qt Creator
* Download Open Source edition of [Qt Creator](https://www.qt.io/download)
* During installation expand version 5.9.6 on list of available versions and select
  the following entries:
  ![Qt installer components](images/QtCreatorComponents.png)

### Others
* Install [Git](https://git-scm.com/downloads)

## Setup environment variables

The following environment variables should be set:

* **QTDIR** with the path where you installed Qt. Example: `QTDIR=C:\Qt\5.9.6`

## Build

To build Spectrecoin you need to do the same steps as we do using Docker.
The latest version can be found [here](https://github.com/spectrecoin/spectre/blob/develop/Docker/Ubuntu/Dockerfile_noUpload).

* Clone the Git repository and cd into the directory
  ```
  » git clone https://github.com/spectrecoin/spectre.git
  » cd spectre
  ```
* Get prebuild library archives, since quite many of users found it hard to
  compile especially on Windows. We provide prebuilt packages for all the
  libraries required to compile Spectrecoin wallet. Go ahead and download all
  the libraries from the following links:
  * https://github.com/spectrecoin/resources/raw/master/resources/Spectrecoin.Prebuild.libraries.win64.zip
  * https://github.com/spectrecoin/resources/raw/master/resources/Spectrecoin.QT.libraries.win64.zip
  * https://github.com/spectrecoin/resources/raw/master/resources/Spectrecoin.Tor.libraries.win64.zip

  Unzip downloaded Prebuild-, QT- and Tor-libraries.zip into the root folder
  of your Git clone. Once done properly you should end up with *src* and
  *packages64bit* all into one folder.

* Perform the build
  ```
  » win-genbuild.bat
  » win-build.bat
  ```

## Notes:
* The Tor libraries zip contains simply the official Tor binaries and are only
  required at runtime.
* The libraries contained in Spectrecoin.QT.libraries.win64.zip have been automatically
  gathered by QT with the windeployqt tool. See http://doc.qt.io/qt-5/windows-deployment.html
