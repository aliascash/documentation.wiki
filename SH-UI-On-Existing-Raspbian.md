# Installation of Alias wallet Shell-UI on existing Raspbian system (or other Linux systems)

## Install dependencies:
```
# Debian Stretch:
#boostVersion=1.62.0
#libEventVersion=2.0-5
# Debian Buster:
boostVersion=1.67.0
libEventVersion=2.1-6

sudo apt-get update && sudo apt-get upgrade
sudo apt-get install -y --no-install-recommends \
    bc \
    ca-certificates \
    dialog \
    git \
    mc \
    libboost-chrono${boostVersion} \
    libboost-filesystem${boostVersion} \
    libboost-program-options${boostVersion} \
    libboost-thread${boostVersion} \
    libevent-${libEventVersion} \
    libtool \
    libseccomp2 \
    tor \
    wget
```

## Go into home directory and clone Shell-UI Git repository:
```
cd
git clone https://github.com/aliascash/alias-sh-rpc-ui --branch improvements
```

## Define aliases for ui-start and daemon handling:
```
echo "alias ui='/home/$(whoami)/alias-sh-rpc-ui/aliaswallet_rpc_ui.sh'" >> /home/$(whoami)/.bash_aliases
echo "alias wallet-start='sudo systemctl start aliaswalletd'"                  >> /home/$(whoami)/.bash_aliases
echo "alias wallet-stop='sudo systemctl stop aliaswalletd'"                    >> /home/$(whoami)/.bash_aliases
echo "alias wallet-status='sudo systemctl status aliaswalletd'"                >> /home/$(whoami)/.bash_aliases
```

To use these aliases, you need to logout and login again.

## Create service aliaswalletd
```
sudo wget https://raw.githubusercontent.com/aliascash/pi-gen/alias/stage3/01-install-aliaswalletd/files/aliaswalletd.service -O /lib/systemd/system/aliaswalletd.service
```

Modify entry `User=pi` on `/lib/systemd/system/aliaswalletd.service` according to your used account.

```
sudo systemctl enable aliaswalletd
```
