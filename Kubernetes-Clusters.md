Goal: To setup a master-worker K8s cluster using Rancher.

Prerequisites: We need 3 VM's. (To be on safer side, anything above 8GB RAM should be sufficient).

Now that we installed Rancher in Step-1. We will setup the Kubernetes cluster from the Rancher UI.

**1. Setting up etcd, worker and master. (First VM).**

1.First we will login to your Rancher dashboard. Click on Add Cluster at the top of the page.
2.After that we will Select existing nodes.
3.We will give any Cluster Name of our choice and keep everything as default.
4.Then click Next.
5.For the Node Role, we will select etcd, control plane and worker and click on advanced options. (Very Important)
6.After that we will enter the public IP address on any one VM and give a node name. We can ignore the field Node Internal address.

<img width="1171" alt="Setting up etcd, worker and master" src="https://user-images.githubusercontent.com/84340281/166452871-a302d54e-6875-487c-b14f-7a12777688e0.png">

7.Now, copy the command and run this command on the VM whose IP address you mentioned.
8.After a minute we will get a message. So the node is registered.
After waiting for 5-10 mins, we should see the cluster to be in Active state.

<img width="723" alt="Cluster" src="https://user-images.githubusercontent.com/84340281/166454167-dee5860c-db87-4a54-958f-93d1b848915d.png">


So, we have one master and one worker pointing to the same node.

2. Setting up the remaining workers.

1.Now, on the home screen we will click on three dots of the cluster we setup. Then click on Edit.

<img width="1247" alt="Cluster Remaining" src="https://user-images.githubusercontent.com/84340281/166454731-4cfbd647-73bc-488d-b360-e51fb59d0a6d.png">


2.Go to the bottom. And now select worker as Node role and update the IP address of a different VM. This VM will act as a worker node.


<img width="1174" alt="IP" src="https://user-images.githubusercontent.com/84340281/166455215-95647491-8db2-4691-a08e-32c2014cdbc4.png">


Copy the command again and run this on the VM (whose IP address we mentioned above).
Repeat the above steps for the third VM. Your final dashboard should look something like this.

<img width="1242" alt="Final Dashboard" src="https://user-images.githubusercontent.com/84340281/166455354-76c00c30-0e43-4388-b1c6-2d0f9a67bda5.png">

Now, before proceeding to the next steps. We have created 3 partitions to all the VM's for setting up the Databases. We have adapted the [write-up](https://github.com/airavata-courses/CloudElves/wiki/Homework-4:-Custos-Attaching-Volumes-to-Worker-Nodes) by Team CloudElves. 


[Prev](https://github.com/airavata-courses/epsilon/wiki/Installing-Rancher)                   


[Next](https://github.com/airavata-courses/epsilon/wiki/Volume-Partioning)


[Back](https://github.com/airavata-courses/epsilon/wiki/Project-4) 
