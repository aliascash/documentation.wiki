# How to build Spectrecoin on Windows

In the following a short description how to build Spectrecoin on Windows 10

## Preparing build system

The following applications and tools must be installed, preferably on default path:

### Visual Studio 2019
* Download and install community edition of [Microsoft Visual Studio 2019](https://visualstudio.microsoft.com/downloads/)
* Via Windows Start menu choose *Visual Studio Installer*, modify your installation
  and choose the following components to install:

  ![Visual Studio installer components](images/VSInstallerComponents.png)

* If you'r on a non-english Windows, you need to install the English language pack too:

  ![Visual Studio installer components](images/VSInstallerComponentsLanguage.png)


### Qt Creator
* Download Open Source edition of [Qt Creator](https://www.qt.io/download)
* During installation expand the desired version on list of available versions
  and select the following entries. You could install as many versions as you want
  but you need at least one of them:

  * Qt5.15.x:

    ![Qt installer components](images/Qt5.15_Windows.png)

  * Qt5.14.x:

    ![Qt installer components](images/Qt5.14_Windows.png)

  * Qt5.12.x:

    ![Qt installer components](images/Qt5.12_Windows.png)

### Others
* Install [Git](https://git-scm.com/downloads)

## Setup environment variables

The following environment variables should be set:

* **QTDIR** with the path where you installed Qt. Example: `QTDIR=C:\Qt\5.15.0`
* **VSDIR** with the path where you installed Visual Studio. Example: `QTDIR=C:\Program Files (x86)\Microsoft Visual Studio\2019`

## Build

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
