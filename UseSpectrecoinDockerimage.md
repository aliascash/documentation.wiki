# How to use Spectrecoin Docker image

The following sections describe how to use the ready-to-run Spectrecoin Docker image

## Linux

### Overview

The following description will guide you through the setup of *Spectrecoin* as a
Docker image. Beside the pure *Spectrecoin* image we will setup a second Image
with our *Shell-UI* for easy usage of the *Spectrecoin* wallet using ssh.


### Installing Docker-CE

To use our Docker image on a Linux system, you need to install Docker as the one and only Requirement. Because
of this it is completely up to you, wich host system you use. You can find the steps for your preferred Linux
distribution on the [official installation description](https://docs.docker.com/install/). See section `Linux`
on the navigation on the left.



### Get Spectrecoin Docker image

You can download (pull) the desired version of the image using the following command:

```
$ docker pull spectreproject/docker-spectrecoind:<version>
```

Please replace `version` with the version you like to run. The available versions are visible on the
[corresponding project on DockerHub](https://cloud.docker.com/u/spectreproject/repository/docker/spectreproject/docker-spectrecoind).
If you use *latest*, you will always use the bleeding edge version, as with `docker pull ...` the
lastest version will be pulled. If you define a dedicated version, you will stay on that particular
version until you manually change the used version to a new one.

To be on the safe side, the suggestion is to *use a defined version* instead of *latest*.



### Prepare data storage

Now we need to prepare the data storage. This is the location where you
put your `wallet.dat`, where the blockchain data etc. is stored and where
the [Shell-UI](https://github.com/spectrecoin/spectrecoin-sh-rpc-ui)
resides. The Shell-UI could be used for easy administration of your wallet
using `ssh`.

To do so it is recommended to use a so called `Docker Volume`. This is
some kind of a data store which is reusable during subsequent (re-)starts
of new Docker containers.

Create an empty volume with this command:

```
$ docker volume create spectrecoin-data
```


### Prepare Docker volume

To put your `wallet.dat` file and even the bootstrap blockchain data into the volume as well as install
the Shell-UI, we need to perform the next steps.

We will use another [Docker image with activated SSH](https://hub.docker.com/r/hermsi/alpine-sshd)
and mount the created volume to this container. So we're able to copy `wallet.dat` and bootstrap
blockchain into the volume.

Pull the image and start it with mounted volume using these commands. Some hints:
* Change the given root password to a different one
* You might also change the mapped port from 1337 as in the example below to a different value.
  This is the port you need to use for ssh access later.

```
$ docker pull hermsi/alpine-sshd
$ docker run \
    --name spectrecoin-data \
    --publish=1337:22 \
    --env ROOT_PASSWORD=MyRootPW123 \
    -v spectrecoin-data:/spectrecoin \
    -d \
    hermsi/alpine-sshd
```

The first Docker container is running now and can be accessed on port 1337 using ssh.



### Prepare Shell-UI

Now we need to install the Shell-UI. To do so, you can go into the container from the host
system using docker itself or you can just ssh into the container. Up to you. ;-)

The following example uses docker. Please perform the following commands. Two important
hints for now:
* Replace `IP_OF_DOCKER_HOST` with the IP of the machine on which your Spectrecoin Docker image is running
* To prevent errors, you better copy and paste the commands ;-)

```
# docker exec -it spectrecoin-data /bin/bash
bash-5.0# cd spectrecoin
bash-5.0# apk add git dialog bc curl ncurses
bash-5.0# git clone https://github.com/spectrecoin/spectrecoin-sh-rpc-ui.git
bash-5.0# mkdir .spectrecoin
bash-5.0# sed "s/^rpcconnect=.*$/rpcconnect=IP_OF_DOCKER_HOST/g" spectrecoin-sh-rpc-ui/sample_config_daemon/spectrecoin.conf > .spectrecoin/spectrecoin.conf
bash-5.0# echo "printtoconsole=1" >> .spectrecoin/spectrecoin.conf
bash-5.0# echo "disablewallet=1" >> .spectrecoin/spectrecoin.conf
bash-5.0# cd
bash-5.0# ln -s /spectrecoin/.spectrecoin/ .spectrecoin
```

### Initial data

In the next step we copy your `wallet.dat` and optionally the content of bootstrap archive right
into the folder `/spectrecoin/.spectrecoin/`. If you don't have a wallet.dat right now, the
Spectrecoin daemon will create one.

**But be warned: At the moment the usage of seed words is not possible if
using our Docker image a/o the Shell-UI. So you might create a `wallet.dat`
with our graphical wallet using seed words and copy this `wallet.dat` over.
**

#### Copy `wallet.dat` using scp tool

Your `wallet.dat` and the blockchain bootstrap data can be copied from a different machine using
an scp tool like [WinSCP](https://winscp.net/eng/index.php) right into the folder `/spectrecoin/.spectrecoin`.

#### Copy `wallet.dat` from Docker host using Docker

If `wallet.dat` is already on the same machine where the container is running, it can be copied
into the data volume with docker itself.

```
$ docker cp wallet.dat spectrecoin-data:/spectrecoin/.spectrecoin/
```


### Prepare Bootstrap data

Download latest [bootstrap archive](https://download.spectreproject.io/files/bootstrap/BootstrapChain.zip)
and extract it. Afterwards copy the file `blk0001.dat` as well as the whole folder `txleveldb` into the volume.

```
$ mkdir -p Bootstrap/extracted
$ cd Bootstrap
$ wget https://download.spectreproject.io/files/bootstrap/BootstrapChain.zip
$ cd extracted
$ unzip ../BootstrapChain.zip
$ docker cp blk0001.dat spectrecoin-data:/spectrecoin/.spectrecoin/
$ docker cp txleveldb spectrecoin-data:/spectrecoin/.spectrecoin/
$ cd ..
$ rm -rf extracted
```

After this step the data volume is ready to be used with the Spectrecoin image.


## Start Spectrecoin Docker image

Now everything is prepared to run Spectrecoin!

Perform these command to start the Spectrecoin Docker image with mounted
data volume:

```
# docker run \
    --name=spectrecoin \
    -v spectrecoin-data:/spectrecoin/ \
    -p 8332:8332 \
    -d \
    spectreproject/docker-spectrecoind:<version>
```

## Use the Shell-UI

To use the Shell-UI you either need to ssh into the data-container or connect
directly into it from the Docker host. As above always used, that would be
like this:

```
# docker exec -it spectrecoin-data /bin/bash
bash-5.0#
```

Now you're on the cmdline on the running data container and you can use the
Shell-UI from here.

Hint: Use Tab-completion here! Just type the first one or two letters
and push Tab to complete the rest.

```
bash-5.0# /spectrecoin/spectrecoin-sh-rpc-ui/spectrecoin_rpc_ui.sh
```

If you got a message regarding the update of the default RPC password with
a generated one or if the Shell-UI can't connect to the daemon, you need
to restart the other container (the one with the running *Spectrecoin* daemon)

```
# docker stop spectrecoin && docker start spectrecoin
```

Some hints:
* Please keep in mind that the real Spectrecoin daemon is running on the other
container and the Shell-UI is accessing it using `curl`.
* Some functions on the Shell-UI will not work as the daemon is running on a
  different machine (container), e. g. if you want to stop the daemon during
  exit of the Shell-UI.


### Stop ssh container

The ssh container is only required if you want to use the Shell-UI. So it
could be stopped and restartet later:

```
$ docker stop spectrecoin-data
```

Restart the container just with docker start:

```
$ docker start spectrecoin-data
```


### Additional environment vars

As long as no `spectrecoin.conf` is existing on the data volume, you can start
the Spectrecoin image with two additional options to set the RPC user and RPC
password.

```
$ docker run \
    --name=spectrecoin \
    -p 8332:8332 \
    -e RPCUSER=mysecretrpcuser \
    -e RPCPASSWORD=mysecretrpcpassword \
    -v spectrecoin-data:/spectrecoin \
    -d \
    spectreproject/docker-spectrecoind:<version>
```

All other entries on the config file will be created with default values.


## Synology

Tbd but more or less the same steps as above regarding container configuration.


## Windows

Tbd...
