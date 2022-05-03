> Original Steps and files provided by Team Terra! [Link to their Wiki](https://github.com/airavata-courses/terra/wiki/Setting-up-Baremetal-Kubernetes-Cluster)

We tried to deploy the Kubernetes cluster using Rancher but there were many issues with it. I don't have too many hopes with this too.
Please read till the end to know whether to use this or not!

## You will need the following things:
1. Terraform and OpenStack CLI to create instances.
2. Ansible to set up Kubernetes. 
3. Run Kubernetes yaml files to start deployments and services. 
4. You do not need to have any instances. If you need one it will be mentioned. 

Steps:
1) Use a remote machine to set up Ansible. This can be a small VM only for this purpose. Later you can use this as a [JumpHost](https://en.wikipedia.org/wiki/Jump_server) to add a security layer for your clusters. 

2) Refer this [link](https://docs.jetstream-cloud.org/ui/cli/openrc/) to download a openrc file to the VM. 
Run the following command after downloading:
```
source <openrc file name without angle brackets>
```

To test you can run:

```
pip3 install python-openstackclient
openstack flavor list
```
You should see a list of available VMs that you can create. 

3) Run the following command to generate a public IP
```
openstack floating ip create public
```
This is the IP of the master node. 

4) Copy the contents of [file](https://github.com/airavata-courses/terra/blob/ansible-kub-setup/instance-creation.sh) into a file on your ansible VM. 
5) Run the following (edit all the fields):
```
export IP=<masterip you generated>
export CLUSTER=<team-name/doesnt matter>
```
Next run the following:
```
bash <file-created-in-step-4>
```
6) This will take some time. But you should be logged into the master node directly. If not run the following:
```
ssh ubuntu@$IP
sudo su
```
7) Test the cluster(You will need to be root)
```
kubectl get pods -A
```
The pods should be in a running state. 

After this, you will need to do the volume partitioning again. You can follow our [wiki](https://github.com/airavata-courses/epsilon/wiki/Volume-Partioning) or follow the original writeup from [Team CloudElves](https://github.com/airavata-courses/CloudElves/wiki/Homework-4:-Custos-Attaching-Volumes-to-Worker-Nodes).


