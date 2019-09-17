# Installation of Spectrecoin-sh-ui on existing Raspbian system (or other Linux systems)

## Install dependencies:
```
sudo apt-get update && sudo apt-get upgrade
sudo apt-get install -y --no-install-recommends \
    bc \
    ca-certificates \
    dialog \
    git \
    mc \
    libboost-chrono1.67.0 \
    libboost-filesystem1.67.0 \
    libboost-program-options1.67.0 \
    libboost-thread1.67.0 \
    libevent-2.1-6 \
    libtool \
    libseccomp2 \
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
