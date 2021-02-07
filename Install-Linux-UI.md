# How to install Alias wallet on x86-64 Linux

In the following a description on how to install Alias wallet.

WIP! ;-)

```
apt-get update
apt-get install -y \
	apt-transport-https \
	curl \
	gpg-agent \
	libqt5quickwidgets5 \
	mc \
	qml-module-qtquick2 \
	qml-module-qtwebchannel \
	qml-module-qtwebengine \
	qml-module-qtwebsockets \
	qml-module-qtwebview \
	unzip \
	wget
```


Install Tor:
See https://2019.www.torproject.org/docs/debian.html.en

```
echo "deb https://deb.torproject.org/torproject.org bionic main"      > /etc/apt/sources.list.d/tor.list
echo "deb-src https://deb.torproject.org/torproject.org bionic main" >> /etc/apt/sources.list.d/tor.list

curl https://deb.torproject.org/torproject.org/A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89.asc | gpg --import
gpg --export A3C4F0F979CAA22CDBA8F512EE8CBC9E886DDD89 | apt-key add -
apt update
apt install -y tor deb.torproject.org-keyring
```

Install the wallet and bootstrap data:

```
cd
wget https://download.alias.cash/files/bootstrap/BootstrapChain.zip
wget https://download.alias.cash/files/4.3.1/Alias-4.3.1-425be867-Ubuntu-18-04.tgz

mkdir ~/.aliaswallet
cd ~/.aliaswallet
unzip ../BootstrapChain.zip
cd /
tar xzf ~/Alias-4.3.1-425be867-Ubuntu-18-04.tgz
```
