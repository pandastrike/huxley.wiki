# Overview
Huxley is more than the code in this repository.  It uses a library of several open-source components to accomplish its ends.  Huxley is designed to shield you from this complexity and provide you with one interface to get stuff done.  That interface is the Huxley API server.  

### Installation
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

With the SSH Agent running, the server will generate its own master SSH key pair and add it to the agent's identity.  This will grant it access to every cluster it creates.

By default, the API server responds to HTTP requests on port 8080.  You can edit this port by changing the port in `huxley/huxley-api/src/server.coffee`.  You may also wish to establish SSL protection so credentials are not passed in-the-clear.  One easy solution is to use an SSL terminated load balancer so AWS handles the certificate details.

Wherever you end up running the API server, you'll have to point your CLI tool at it.  So remember the server's URL and share it with your team.