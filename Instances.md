Instances
====
This relates to EC2 instances with AWS, since that's the first service that Huxley will support.

## Storage on Instances Running CoreOS
It is possible to add ephemeral storage to each machine in the cluster and mount the Docker host to that drive before "Docker.service" starts.  The amount of additional storage you get depends on the EC2 instance you're using.  Look here for more...

http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/InstanceStorage.html