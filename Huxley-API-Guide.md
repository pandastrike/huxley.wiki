### Installation
The Huxley API server is easily installed.  You can run the server locally on your machine, in a Docker container, or on a cloud instance.  **You must make sure that your platform has openssh installed.**

Now, install the API server and activate.
```shell
# Pull down the huxley repository and install dependencies.
git clone https://github.com/pandastrike/huxley.git
cd huxley/huxley-api
npm install
npm start
```
By default, the API server responds to HTTP requests on port 8080.  Wherever you end up running the API server, you'll need to point your CLI tool at it (see below).  So remember the server's URL and share it with your team.