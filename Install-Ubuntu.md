# How to install the Alias wallet on Ubuntu 18.04 and 20.04

In the following a short description how to install Alias daemon und
UI wallet on Ubuntu 18.04 and 20.04.

## Preparing system

Update package lists and update system:

```
sudo apt-get update -y && apt-get upgrade -y
```

Depending on your used system, define some versions.
Ubuntu 18.04:
```
boost_version=1.65.1
libevent_version=2.1-6
```

Ubuntu 20.04:
```
boost_version=1.67.0
libevent_version=2.1-7
```

After that, install runtime dependencies:

```
sudo apt-get install -y --no-install-recommends \
    ca-certificates \
    libboost-chrono${boost_version} \
    libboost-filesystem${boost_version} \
    libboost-program-options${boost_version} \
    libboost-thread${boost_version} \
    libcap2 \
    libevent-${libevent_version} \
    libqt5quick5 \
    libqt5svg5 \
    libqt5webchannel5 \
    libqt5websockets5 \
    libqt5webview5 \
    libqt5webengine5 \
    libtool \
    libseccomp2 \
    obfs4proxy \
    qml-module-qtquick2 \
    qml-module-qtwebview \
    tor \
    wget
```

See up2date list of runtime dependencies on corresponding [Dockerfile](https://github.com/aliascash/alias-wallet-base/blob/develop/Ubuntu/Dockerfile_18_04).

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
