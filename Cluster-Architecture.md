# Anatomy of a Huxley Cluster
Huxley is built around the [Cluster-Applicatioin-Microservice (CAM) model][1] for deployment and continuous integration.  This allows it to understand and gracefully manipulate your deployments running in the cloud.  What follows is a description of what Huxley builds for you at the cluster level.

## Clustering Docker Containers
Huxley starts with the CloudFormation template of a CoreOS cluster.  This template is a set of EC2 instances that is already an impressive platform, but Huxley takes it further.  We install the cluster in an AWS Virtual Private Cloud (VPC), which gives us a lot of power. Using the VPC, we establish SecurityGroups and a private Route53 hosted zone.  We can freely create hostnames that are either exposed to the public Internet or available only within the cluster.

You shouldn't think of this as cluster of 3 (or more) EC2 instances.  The above addressing allows us to setup a logical cluster of perhaps dozens of Docker containers.  And because we have both public and private cluster domains, you can securely create arbitrary network toplogies with your containers.  

## The Semi-Autonomous Cluster
It's not enough to setup the public and private cluster domains.  You need to be able to efficiently deploy your code to the cluster and keep it updated.  Huxley provides servers that come built into every cluster.  They act as your agents, automating tasks needed to maintain your deployment.  Together, they imbue the cluster with a self-sufficiency and near autonomy that will change how you think about DevOps. 

### The Hook Server
The hook server (short for git webhook) is the cluster-level git repository for your code.  This serves two purposes:

We use the repo to store a githook.  This is a deployment script that gets triggered when we `git push` to the hook server.  This is combined with our flexible [Launch Description][2] concept to yield a deployment cascade capable of deploying your project while remaining unopinionated.  A sophisticated, multi-container app may be deployed by a single git command.  Githooks are built and placed on the hook server using the tool [panda-hook][3], since they are not normally transfered with git commands.

Services may pull from this repo when they deploy.  This is especially important for private repositories.  Services don't need special credentials, making them more interchangeable.  Your private repo is securely exposed to the whole cluster, but not the Internet.

### The Kick Server
The kick server (short for sidekick) is your proxy on the cluster.  It's a a Node server with your cloud platform credentials, and it's an integral part of what makes a Huxley cluster special.  Without having to store your information in every service, you can automate their access to authenticated requests to your cloud provider.  Services may make simple HTTP requests into the kick server and request an action.  You'll never have to fuss with the AWS Console to get your services setup.

In the current iteration, the kick server is used by services to alter either public or private DNS records.  However, as there are several features in the development pipeline.  We will soon offer application and microservice monitoring.  And this leads to offering the ability to setup high-availability services via Elastic Load Balancing and, eventually, autoscaling.    

Please see the [panda-kick project][4] to see the kick server's codebase.

[1]:https://github.com/pandastrike/huxley/wiki/CAM-Model
[2]:https://github.com/pandastrike/huxley/wiki/Launch-Descriptions
[3]:https://github.com/pandastrike/panda-hook
[4]:https://github.com/pandastrike/panda-kick