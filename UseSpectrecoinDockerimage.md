# How to use Spectrecoin Docker image

The following sections describe how to use the ready-to-run Spectrecoin Docker image

## Linux

### Installing Docker-CE

To use our Docker image on a Linux system, you need to install Docker as the one and only Requirement. Because
of this it is completely up to you, wich system you use. You can find the steps for your preferred Linux
distribution on the [official installation description](https://docs.docker.com/install/). See section `Linux`
on the navigation on the left.



### Pull spectrecoind Docker image

You can download the desired version of the image using the following command:

```
$ docker pull spectreproject/docker-spectrecoind:<version>
```

Please replace `version` with the version you like to run. The available versions are visible on the
[corresponding project on DockerHub](https://cloud.docker.com/u/spectreproject/repository/docker/spectreproject/docker-spectrecoind).

After this you have the Docker image locally on your system.



### Prepare data storage - Part 1

Now we need to prepare the data storage. This is
the location where you put your `wallet.dat` and where the blockchain data etc. is stored.

To do so it is recommended to use a so called `Docker Volume`. This is some kind of a data store which is
reusable during subsequent (re-)starts of new Docker containers.

Create a new empty volume with this command:

```
$ docker volume create spectrecoin-data
```

To put your `wallet.dat` file and even the bootstrap blockchain data into the volume, we need to perform an
intermediate step.



### Prepare data storage - Part 2

We will use another [Docker image with activated SSH](https://hub.docker.com/r/hermsi/alpine-sshd)
and mount the created volume to this container. So we're able to copy `wallet.dat` and bootstrap
blockchain into the volume:

```
$ docker pull hermsi/alpine-sshd
$ docker run \
    --name spectrecoin-data
    --rm \
    --mount spectrecoin-data:/data \
    --publish=1337:22 \
    --env ROOT_PASSWORD=MyRootPW123 \
    -v spectrecoin-data:/data \
    -d \
    hermsi/alpine-sshd
```

Now we have a running Docker container, which can be accessed on port 1337 using ssh. Inside of the
container there's the directory `/data/`, which is in fact the previously created Docker volume
`spectrecoin-data`.

The next step will be to copy `wallet.dat` and optionally the content of bootstrap archive right
into the folder `/data/.spectrecoin/`. This can be done from a different machine using an scp tool
like [WinSCP](https://winscp.net/eng/index.php). Do not forget to create the folder `.spectrecoin
inside of `/data/`!

If `wallet.dat` and bootstrap data is already on the same machine, it can be copied right with
docker itself:



#### wallet.dat / spectrecoin.conf

The first step will create the folder `.spectrecoin` on the volume.

```
$ docker exec -it spectrecoin-data mkdir /data/.spectrecoin
```

Now `wallet.dat` and optionally also `spectrecoin.conf`

```
$ docker cp wallet.dat spectrecoin-data:/data/.spectrecoin/
$ docker cp spectrecoin.conf spectrecoin-data:/data/.spectrecoin/
```



#### Bootstrap data

```
$ docker cp blk0001.dat spectrecoin-data:/data/.spectrecoin/
$ docker cp txleveldb spectrecoin-data:/data/.spectrecoin/
```

After this step the data volume is ready to be used with the Spectrecoin image.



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
