# How to install the Alias wallet on Ubuntu 18.04

In the following a short description how to install Alias daemon und
UI wallet on Ubuntu 18.04.

## Preparing system

Update package lists and update system:

```
sudo apt-get update -y && apt-get upgrade -y
```

Install runtime dependencies:

```
sudo apt-get install -y --no-install-recommends \
    ca-certificates \
    libboost-chrono1.65.1 \
    libboost-filesystem1.65.1 \
    libboost-program-options1.65.1 \
    libboost-thread1.65.1 \
    libcap2 \
    libevent-2.1-6 \
    libqt5webchannel5 \
    libtool \
    libseccomp2 \
    obfs4proxy \
    qtwebengine5-dev \
    tor \
    wget
```

See up2date list of runtime dependencies on corresponding [Dockerfile](https://github.com/alias-cash/alias-wallet-base/blob/develop/Ubuntu/Dockerfile_18_04).

## Install Alias binaries

To install the two binaries `aliaswallet` (UI) and `aliaswalletd` (daemon)
from [download](https://download.alias.cash/)
just extract the downloaded archive on the filesystem root. The archive
contains the proper directory structure, so the binaries will be located
below `/usr/local/bin/`. Please note to update the used download URL with
the current download URL!

Here are the steps to do:

```
cd /tmp/
wget https://download.alias.cash/files/4.3.0/Alias-4.3.0-...-Ubuntu-18-04.tgz
cd /
sudo tar xzf /tmp/Alias-4.3.0-...-Ubuntu-18-04.tgz
```

## Start UI wallet

On the cmdline (a terminal) you can just type `aliaswallet`
Now you can use them right from the cmdline.
