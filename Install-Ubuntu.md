# How to install Spectrecoin on Ubuntu 18.04

In the following a short description how to install Spectrecoin daemon und UI wallet
on Ubuntu 18.04.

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

See up2date list of runtime dependencies on corresponding [Dockerfile](https://github.com/spectrecoin/spectre-base/blob/develop/Ubuntu/Dockerfile_18_04),
which is used to build Spectrecoin on our [Continuous Integration](https://ci.spectreproject.io/job/Spectrecoin/job/spectre/).

## Install Spectrecoin binaries

To install the two binaries *spectrecoin* (UI) and *spectrecoind* (daemon)
from [download](https://spectreproject.io/index.html#downloads)
just extract the downloaded archive on the filesystem root. The archive
contains the proper directory structure, so the binaries will be located
below `/usr/local/bin/`. Please note to update the used download URL with
the current download URL!

Here are the steps to do:

```
cd /tmp/
wget https://github.com/spectrecoin/spectre/releases/download/4.1.0/Spectrecoin-4.1.0-8d027257-Ubuntu-18-04.tgz
cd /
sudo tar xzf /tmp/Spectrecoin-4.1.0-8d027257-Ubuntu-18-04.tgz
```

## Start UI wallet

On the cmdline (a terminal) you can just type `spectrecoin`
Now you can use them right from the cmdline.
