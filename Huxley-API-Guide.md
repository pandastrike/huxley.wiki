# Overview
Huxley is more than the code in this repository.  It uses a library of several open-source components to accomplish its ends.  Huxley is designed to shield you from this complexity and provide you with one interface to get stuff done.  What follows is a description of the clusters Huxley builds for you.


### Installation
The Huxley API server is easily installed.  You can run the server locally on your machine, in a Docker container, or on a cloud instance.  **You must make sure that you have OpenSSH installed.**

Now, install the API server and activate.
```shell
# Pull down the huxley repository and install dependencies.
git clone https://github.com/pandastrike/huxley.git
cd huxley/huxley-api
npm install
npm start
```
By default, the API server responds to HTTP requests on port 8080.  Wherever you end up running the API server, you'll need to point your CLI tool at it (see below).  So remember the server's URL and share it with your team.