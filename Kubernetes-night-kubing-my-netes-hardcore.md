Good linux command and Kubers
Kubernetes

Scope usually one person on Linux team is responsible for Kubes cluster

Main priority Find anomalies on micro and containerized services such as Falco also redeploy anything in an inject that needs to be on a Kubes cluster

Manage all of the services on the environment and make sure that everything in scope for what moderators want

***

Master node in the environment is the controller for all of the services that keeps track of the workers and itself (Centralized management)

Worker nodes the machines that are responsible for running the services can be scaled to however large you want depending on scope.

Kube Network The bridge/segmented network that keeps track of all of the nodes?

Key features,

Self healing if something fails it will automatically try to fix and restart itself till it works

Load balancing itself distributes network traffic to ensure high availability

storage orchestration automatically mounts storage of choice

Automated rollouts and rollbacks if it's in the Kubernetes field

Find out how to deploy my own cluster and run falco and nginx


uname: goober
passwd neccdc 

After kubernetes made 

Install falco via helm 
Kubectl get pods -A

Kubeadm token create - -print-join-command >> [thing.sh](http://thing.sh/)
- `ip addr show`
- this can show you the ip and other network information 