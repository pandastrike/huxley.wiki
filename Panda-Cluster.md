# Panda-Cluster
Panda-Cluster is a library built as part of the Huxley project to manage clusters and monitor their state.

---
## create (options)
This function spins up a CoreOS cluster using AWS resources.  Clusters accept sophisticated configuration instructions.  This function starts with the "official" EC2 image maintained by CoreOS and adds customization.  To briefly describe: the cluster is installed in a Virtual Private Cloud, given a private Route53 hosted zone, and given a standard set of services that form cluster-infrastructure.  Please see [cluster-architecture.md][1] for more information.

### options - [See Schema][create] --ToDo Update

## delete (options)
This function deletes a CoreOS cluster, meaning it stops and removes all EC2 machines involved, deletes the stack resources, and deletes any related resources (like DNS records).  This is not a suspension, but a total, irreversible destruction of the cluster.  

### options - [See Schema][delete] --ToDo Update

[architecture]:https://github.com/pandastrike/huxley/wiki/Cluster-Architecture
[create]:https://github.com/pandastrike/panda-cluster/blob/master/schema/create.json
[delete]:https://github.com/pandastrike/panda-cluster/blob/master/schema/delete.json
