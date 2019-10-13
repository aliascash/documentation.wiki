# Installation of Spectrecoin-sh-ui on existing Raspbian system (or other Linux systems)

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

## Go into home directory and clone Spectrecoin-sh-ui Git repository:
```
cd
git clone https://github.com/spectrecoin/spectrecoin-sh-rpc-ui --branch improvements
```

## Define aliases for ui-start and daemon handling:
```
echo "alias ui='/home/$(whoami)/spectrecoin-sh-rpc-ui/spectrecoin_rpc_ui.sh'" >> /home/$(whoami)/.bash_aliases
echo "alias wallet-start='sudo systemctl start spectrecoind'"                 >> /home/$(whoami)/.bash_aliases
echo "alias wallet-stop='sudo systemctl stop spectrecoind'"                   >> /home/$(whoami)/.bash_aliases
echo "alias wallet-status='sudo systemctl status spectrecoind'"               >> /home/$(whoami)/.bash_aliases
```

## Create service spectrecoind
```
sudo wget https://raw.githubusercontent.com/spectrecoin/pi-gen/spectrecoin/stage3/01-install-spectrecoind/files/spectrecoind.service -O /lib/systemd/system/spectrecoind.service
```

Modify entry `User=pi` on `/lib/systemd/system/spectrecoind.service` according to your used account.

```
sudo systemctl enable spectrecoind
```
