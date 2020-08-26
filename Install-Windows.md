# How to install the Alias wallet on Windows

In the following a short description how to install Alias on Windows 10

## Download the installer

Go to the [Alias download area](https://download.alias.cash) and download the Windows installer:

![Alias download area](images/WindowsInstallerDownload.png)

## Installation steps

* Start the downloaded executable by double click

  ![License info](images/Installer_05.png)

* Second screen will show the license information

  ![License info](images/Installer_10.png)

* Third screen gives some information regarding the steps the installer will perform

  ![What the installer will do](images/Installer_20.png)

* After this you need to select which components you want to install.
  The installer will detect, if there's existing Alias blockchain data and
  deactivate the Blockchain installation checkbox. If no blockchain data was found,
  the checkbox will be activated. But you have of course the final word! If you have
  existing blockchain data and activate the Blockchain checkbox, the installer will
  wipe out the existing data, download the latest bootstrap archive and install the
  blockchain again.

  ![What to install](images/Installer_30.png)

* In the next step you can choose, which flavour of configuration you want to install:

  ![Flavour to install](images/Installer_40.png)

* The last screen before the installation let you choose where to install Alias.
  If you have already installed Alias with the installer before, the installer
  will detect the previous location and shows this as default.

  ![Where to install](images/Installer_50.png)

* If there's a previous installation, the installer
  will ask to remove it. This is necessary to wipe out potential old and no longer used
  files from the installation location.

  ![Remove previous version](images/Installer_55.png)

* Now the installation will start.

  ![Remove previous version](images/Installer_57.png)

* If previously activated, the bootstrap chain will be downloaded and
  extracted afterwards. If there's already a Bootstrap archive, you can
  choose to reuse it or download a new version.

  ![Bootstrap chain download](images/Installer_58.png)

  The Bootstrap archive is created daily. If you downloaded it last
  time more than a day ago, you should download it again.

  The download and extraction process should look like this:

  ![Bootstrap chain download](images/Installer_60.png)
  ![Bootstrap chain extraction](images/Installer_70.png)

* If the installation is finished, the option to start the Alias wallet is
  activated by default.

  ![Finish installer, start Alias wallet](images/Installer_80.png)
