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

### Using Docker

Instead of manually installing and running the server, you can also install it using [Docker][docker]. Not only does this simplify the installation process tremendously, but you will also benefit from enhanced security gained by running the server in an isolated container. 

You will need to install Docker on the machine that will run the server first. If you do not already have it install, please refer to the [instructions on the Docker Website][docker-install].

Again, if you are going to run alpha 03 or later, you will need Redis as well. We have already prepared a container for you that you can download by running

```bash
docker pull pandastrike/redis
```

Once the image is downloaded, start the container using the following command:

```bash
docker run -d --name redis -p 6379:6379 pandastrike/redis
```

> **NOTE**: it is important that you do **NOT** change the name of the container, as we will use it below.

Now, let's install the Huxley API itself. Again, we have already prepared an image for you:

```bash
docker pull pandastrike/huxley-api
```

Once it's finished downloading, use this command to run it:

```bash
docker run -d --name huxley-api --link redis:redis -p 8080:8080 pandastrike/huxley-api
```

Congratulations! Your Huxley server is now up and running!

[redis]: http://redis.io
[redis-dl]: http://redis.io/download
[docker]: http://docker.com
[docker-install]: https://docs.docker.com/installation/