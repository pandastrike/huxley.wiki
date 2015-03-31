# Overview

Huxley is more than the code in this repository.  It uses a library of several open-source components to accomplish its ends.  Huxley is designed to shield you from this complexity and provide you with one interface to get stuff done.  That interface is the Huxley API server.  

## Installation

The Huxley API server is easily installed.  You can run the server locally on your machine, in a Docker container, or on a cloud instance.  However, you must make sure that you have OpenSSH installed.  This allows the Huxley API server to access the cluster for configuration.

Start by activating your SSH Agent. 
```shell
eval $(ssh-agent)
```

Install the API server, its dependencies, and activate.
```shell
git clone https://github.com/pandastrike/huxley.git
cd huxley/huxley-api
npm install
nohup npm start > huxley.log &
```

> **NOTE**: From alpha-03 onwards, the Huxley server requires [Redis][redis]. You can either install it on the same machine that is going to run the server, or you can use [Docker][docker]. For instructions on the former, refer to your Linux distribution's package manager manual. For instructions on the latter, please see the section [Using Docker](#using-docker), below.

With the SSH Agent running, the server will generate its own master SSH key pair and add it to the agent's identity.  This will grant it access to every cluster it creates.

By default, the API server responds to HTTP requests on port 8080.  You can edit this port by changing the port in `huxley/huxley-api/src/server.coffee`.  You may also wish to establish SSL protection so credentials are not passed in-the-clear.  One easy solution is to use an SSL terminated load balancer so AWS handles the certificate details.

Wherever you end up running the API server, you'll have to point your CLI tool at it.  So remember the server's URL and share it with your team.

## Using Docker

Instead of manually installing and running the server, you can also install it using [Docker][docker]. Not only does this simplify the installation process tremendously, but you will also benefit from enhanced security gained by running the server in an isolated container. 

You will need to install Docker on the machine that will run the server first. If you do not already have it install, please refer to the [instructions on the Docker Website][docker-install].

### Obtaining the images

Before we can run our containerized version of Huxley, we need to obtain a set of images. We can do this in one of two ways:

1. [Download official images from Docker Hub](#1-downloading-images-from-docker-hub)
2. [Build your own images](#2-building-docker-images)

If you are new to Docker, we recommend the first method. The second method is for advanced users.

#### 1. Downloading images from Docker Hub

First, we need Redis, which is needed as a dependency.

```bash
docker pull pandastrike/redis
```

Now, the Huxley API itself:

```bash
docker pull pandastrike/huxley-api
```

That's it! You can skip to [Running the Containers](#running-the-containers), below.

#### 2. Building Docker images

If for any reason you cannot or do not want to run images pulled from the Docker Hub, you can build the required images yourself. The following steps assume that you have already cloned the [Huxley repository][huxley] to your own machine.

First, let's build the image for the Redis container:

```bash
cd <path/to/huxley>/huxley-cli/templates/redis && docker build -t <yourname>/redis .
```

> **NOTE**: in the above command line, replace `<yourname>` with your own name, or your company's name. 

Now, let's build the image for the Huxley API server:

```bash
cd <path/to/huxley>/huxley-api && docker build -t <yourname>/huxley-api .
```

If everything went well, your containers are now ready for action. If you received any errors, review modifications you might have made to the `Dockerfile`s. If your build failed even though you have used an unmodified `Dockerfile`, please [send us an issue][issues], including the `Dockerfile` that failed, and the entire output for the `docker build` command, and we'll try our best to fix it.

### Running the containers

Once you have the required images, we can start our containers. First, let's start Redis:

> **NOTE**: If you built the images yourself, you must replace `pandastrike` with your own chosen name in the commands below.

```bash
docker run -d --name redis -p 6379:6379 pandastrike/redis
```

> **NOTE**: it is important that you do **NOT** change the name of the container (i.e. the `--name` parameter), as we will use it below.

Now, because Huxley API needs to talk to the Redis container, we must link the two together using the following command:

```bash
docker run -d --name huxley-api --link redis:redis -p 8080:8080 pandastrike/huxley-api
```

Congratulations! Your Huxley server is now up and running!


[redis]: http://redis.io
[redis-dl]: http://redis.io/download
[docker]: http://docker.com
[docker-install]: https://docs.docker.com/installation/
[huxley]: https://github.com/pandastrike/huxley
[issues]: https://github.com/pandastrike/huxley/issues