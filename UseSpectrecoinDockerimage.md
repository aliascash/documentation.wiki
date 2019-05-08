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

### Prepare data storage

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

Tbd...

## Windows

Tbd...

## Synology

Tbd...
