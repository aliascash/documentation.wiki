# How to install the Alias wallet on Ubuntu 18.04 and 20.04

In the following a short description how to install Alias daemon und
UI wallet on Ubuntu 18.04 and 20.04.

## Preparing system

Update package lists and update system:

```
sudo apt-get update -y && sudo apt-get upgrade -y
```

Depending on your used system, define some version variables.

For Ubuntu 18.04:
```
boost_version=1.65.1
libevent_version=2.1-6
```

For Ubuntu 20.04:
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
    libqt5quickwidgets5 \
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

## Download and verify Alias binaries

Download the binary archive from our [download Server](https://download.alias.cash/)
and verify the archive by comparing it's checksum with the checksum on
GitHub release area:

```
cd /tmp/
wget https://download.alias.cash/files/4.3.0/Alias-4.3.0-03567dc4-Ubuntu-20-04.tgz
sha256sum Alias-4.3.0-03567dc4-Ubuntu-20-04.tgz
```

The last command print out the checksum of the given file. For the
downloaded archive the output looks like this:

```
04d9369e2d1a4354eff87552d05896c55a5bc839f0dfd2aec632f5e5293ade04  Alias-4.3.0-03567dc4-Ubuntu-20-04.tgz
```

This checksum **must** be identical to the checksum listed at the end of
the corresponding [release notes](https://github.com/aliascash/alias-wallet/releases).

To install the two binaries `aliaswallet` (UI) and `aliaswalletd` (daemon),
just extract the downloaded archive on the filesystem root. The archive
contains the proper directory structure, so the binaries will be located
below `/usr/local/bin/`. Please note to update the used download URL with
the current download URL!

Here are the steps to do:

```
cd /
sudo tar xzf /tmp/Alias-4.3.0-03567dc4-Ubuntu-20-04.tgz
```

## Start UI wallet

On the cmdline (a terminal) you can just type `aliaswallet -version` or
`aliaswalletd -version`, to check if the binary is able to start.

Now you can use them right from the cmdline and check the available
options with `aliaswallet -help`.
