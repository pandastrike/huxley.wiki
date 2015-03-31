# Overview

"Services" is a general term that encompasses anything that you actually want to run on your cluster. Web servers, app servers, databases, API server, caches. Basically, all the components that make up your app.

Huxley runs each of your services in a separate Docker container and automatically distributes them across the cluster. In most cases, this happens completely transparently. There is no need to write your own `Dockerfile`s, because mixins provide pre-configured setups for most use cases.

## Deploying your app

Each time you deploy your app to the hook server, Huxley will automatically re-build all the containers with the new version of your code and restart all the services. The API server collects all the information, including status information about your services as they start up, and make it available to you on the CLI.

### TODO

I've sort of just brain dumped everything I know about services.

- @PandaPup: review for accuracy
- What else should go in here?