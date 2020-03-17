# How to install Spectrecoin on Ubuntu 19.10

In the following a short description how to install Spectrecoin daemon und UI wallet
on Ubuntu 19.10.

## Preparing system

Update package lists and update system:

```
sudo apt-get update -y && apt-get upgrade -y
```

Install runtime dependencies:

```
sudo apt-get install -y --no-install-recommends \
    bc \
    ca-certificates \
    curl \
    dialog \
    git \
    mc \
    tor \
    wget
```

See up2date list of runtime dependencies on corresponding [Dockerfile](https://github.com/spectrecoin/spectre-base/blob/develop/Ubuntu/Dockerfile_19_10),
which is used to build Spectrecoin on our [Continuous Integration](https://ci.spectreproject.io/job/Spectrecoin/job/spectre/).

## Install Spectrecoin binaries

To install the two binaries *spectrecoin* (UI) and *spectrecoind* (daemon)
from [download](https://download.spectreproject.io/) just extract the
downloaded archive on the filesystem root. The archive contains the proper
directory structure, so the binaries will be located below `/usr/local/bin/`.
Please note to update the used download URL with the current download URL!

We're using the binary for Ubuntu 19.04, as it is working on 19.10 as well.  
Here are the steps to do:

```
cd /tmp/
wget https://download.spectreproject.io/files/4.1.0/Spectrecoin-4.1.0-static-x86-64.tgz
cd /
sudo tar xzf /tmp/Spectrecoin-4.1.0-static-x86-64.tgz
```

## Install Shell-UI

tbd

## Start UI wallet

On the cmdline (a terminal) you can just type `spectrecoin`
Now you can use them right from the cmdline.
