# How to use Spectrecoin Docker image

The following sections describe how to use the ready-to-run Spectrecoin Docker image

## Linux

### Installing Docker-CE

To use our Docker image on a Linux system, you need to install Docker as the one and only Requirement. Because
of this it is completely up to you, wich host system you use. You can find the steps for your preferred Linux
distribution on the [official installation description](https://docs.docker.com/install/). See section `Linux`
on the navigation on the left.



### Pull spectrecoind Docker image

You can download the desired version of the image using the following command:

```
$ docker pull spectreproject/docker-spectrecoind:<version>
```

Please replace `version` with the version you like to run. The available versions are visible on the
[corresponding project on DockerHub](https://cloud.docker.com/u/spectreproject/repository/docker/spectreproject/docker-spectrecoind).
If you use `latest`, you will always use the bleeding edge version, as with `docker pull ...` the
lastest version will be pulled. If you define a dedicated version, you will stay on that particular
version until you manually change the used version to a new one.

To be on the safe side, the suggestion is to use a defined version instead of latest.



### Prepare data storage

Now we need to prepare the data storage. This is
the location where you put your `wallet.dat` and where the blockchain data etc. is stored.

To do so it is recommended to use a so called `Docker Volume`. This is some kind of a data store which is
reusable during subsequent (re-)starts of new Docker containers.

Additionally we will create a 2nd volume, which will contain the [Shell-UI](https://github.com/spectrecoin/spectrecoin-sh-rpc-ui)
for easy administration of your wallet using `ssh`.

Create empty volumes with these commands:

```
$ docker volume create spectrecoin-data
$ docker volume create spectrecoin-shell-ui
```


### Prepare Docker volumes

To put your `wallet.dat` file and even the bootstrap blockchain data into the volume as well as install
the Shell-UI, we need to perform the next steps.

We will use another [Docker image with activated SSH](https://hub.docker.com/r/hermsi/alpine-sshd)
and mount the created volume to this container. So we're able to copy `wallet.dat` and bootstrap
blockchain into the volume.

Pull the image and start it with mounted volumes using these commands  
(and change the given root password to a different password!):

```
$ docker pull hermsi/alpine-sshd
$ docker run \
    --name spectrecoin-data \
    --rm \
    --publish=1337:22 \
    --env ROOT_PASSWORD=MyRootPW123 \
    -v spectrecoin-data:/root/.spectrecoin \
    -v spectrecoin-shell-ui:/root/spectrecoin-sh-rpc-ui \
    -d \
    hermsi/alpine-sshd
```

Now we have a running Docker container, which can be accessed on port 1337 using ssh. On the home
directory of root will be the two folders `.spectrecoin` and `spectrecoin-sh-rpc-ui`, which will
be used later. These two folders are in fact the previously created Docker volumes
`spectrecoin-data` and `spectrecoin-shell-ui`.

### Initial data

The next step will be to copy `wallet.dat` and optionally the content of bootstrap archive right
into the folder `/root/.spectrecoin/`.

#### Copy `wallet.dat`

Your `wallet.dat` and the blockchain bootstrap data can be copied from a different machine using
an scp tool like [WinSCP](https://winscp.net/eng/index.php) right into the folder `/root/.spectrecoin`.

#### Copy from host using Docker

If `wallet.dat` is already on the same machine where the container is running, it can be copied
into the data volume with docker itself.

```
$ docker cp wallet.dat spectrecoin-data:/root/.spectrecoin/
```


### Prepare Bootstrap data

Download latest [bootstrap archive](https://download.spectreproject.io/files/bootstrap/BootstrapChain.zip)
and extract it. Afterwards copy the file `blk0001.dat` as well as the whole folder `txleveldb` into the volume.

```
$ docker cp blk0001.dat spectrecoin-data:/root/.spectrecoin/
$ docker cp txleveldb spectrecoin-data:/root/.spectrecoin/
```

After this step the data volume is ready to be used with the Spectrecoin image.

### Prepare Shell-UI

Now we need to install the Shell-UI. To do so, you can go into the container from the host
system using docker itself or you can ssh into the container. Up to you. ;-)

The following example used docker. Please perform the following commands:

```
# docker exec -it spectrecoin-data /bin/ash
root@12345678# apk add git dialog bc bash curl
root@12345678# cd /root/spectrecoin-sh-rpc-ui
root@12345678# git clone https://github.com/spectrecoin/spectrecoin-sh-rpc-ui.git .
```

Don't forget the `.` at the end of the last command!
.  
.  
.  
.  
.  
.  
.  
.  
More to come...

### Stop ssh container

The ssh container is no longer required at this point and can be stopped:

```
$ docker stop spectrecoin-data
```

Because of the used option `--rm` the container will be removed right after the stop.
This will not have any influence on the used volume. It will stay in place, ready to
be used with as it is prepared with your `wallet.dat` file and the bootstrap data.



### Start Spectrecoin Docker image with data volume

To start the Spectrecoin container and use the created data volume, issue the
following command:

```
$ docker run \
    --name=spectrecoin \
    -p 8333:8333 \
    -p 127.0.0.1:8332:8332 \
    -e RPCUSER=mysecretrpcuser \
    -e RPCPASSWORD=mysecretrpcpassword \
    -v spectrecoin-data:/spectrecoin \
    -d \
    spectreproject/docker-spectrecoind:<version>
```



### Connect with Shell-UI

tbd



## Windows

Tbd...



## Synology

Tbd...
