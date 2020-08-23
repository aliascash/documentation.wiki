# How to build the Alias wallet on Ubuntu

In the following a short description how to build `aliaswallet` and
`aliaswalletd` on Ubuntu 18.04 and 20.04

## Preparing build system

Update package lists and update system:

```
apt-get update -y && apt-get upgrade -y
```

Install build time dependencies:

### Ubuntu 18.04
```
apt-get install -y --no-install-recommends \
    autoconf \
    automake \
    build-essential \
    ca-certificates \
    g++ \
    git \
    less \
    libboost1.65-all-dev \
    libcap-dev \
    libevent-dev \
    libqt5network5 \
    libqt5quick5 \
    libqt5quickwidgets5 \
    libqt5svg5-dev \
    libqt5webchannel5-dev \
    libqt5websockets5-dev \
    libqt5webview5-dev \
    libqt5widgets5 \
    libseccomp-dev \
    libssl-dev \
    libtool \
    libz-dev \
    locales \
    make \
    mc \
    openssh-client \
    pkg-config \
    qt5-default \
    qtbase5-dev \
    qttools5-dev-tools \
    qtwebengine5-dev \
    wget
```

The package *mc* (Midnight Commander) is there just for convenience. ;-)

See up2date list of build time dependencies on corresponding [Dockerfiles](https://github.com/alias-cash/alias-wallet-builder/blob/develop/Ubuntu/),
which we use to build Alias on our [Continuous Integration](https://ci.alias.cash/job/Alias/job/alias-wallet/) system.

### Ubuntu 20.04
Install same packages as above but change libboost package to `libboost1.67-all-dev`.


## Build

To build Alias you need to do the same steps as we do using Docker.
The latest version can be found [here](https://github.com/alias-cash/alias-wallet/blob/develop/Docker/Ubuntu/Dockerfile_19_10_noUpload).

* Clone the Git repository and cd into the directory
  ```
  » git clone https://github.com/alias-cash/alias-wallet.git
  » cd alias-wallet
  ```
* Perform the build
  ```
  » ./autogen.sh
  » ./configure --enable-gui
  » make
  ```

The two binaries `aliaswallet` (UI) and `aliaswalletd` (daemon) can be
found in the directory `src` afterwards.

To install them, just do this:

```
cp src/aliaswallet /usr/local/bin/aliaswallet
cp src/aliaswalletd /usr/local/bin/aliaswalletd
```

Now you can use them right from the cmdline.
