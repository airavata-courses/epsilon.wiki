# Epsilon
> (Update) Issues with communication between 
## Installing Rancher 

Log in to the instance where you were assigned a public domain. (public domain of the VM)


1. Setting up SSH:

Copy the public key from your local machine to authorized keys in your remote machine.

To find the public key of your machine type in the below command
```
cat ~/.ssh/id_rsa.pub
```
Paste the content to the authorized keys file on your remote. (Run this on your remote machine)
```
vi ~/.ssh/authorized_keys
```
Paste the public key



2. Configuring cloudmon

Download and extract the modified cloudmon code from this file: (Thanks to Isuru)
```
https://airavata.slack.com/files/U030JR7JXDF/F03CA28HZ6J/cloudman.zip
```


Modify the sample.ini file present in the Inventory/sample.ini
1. Update the agent to your domain name.
2. Update the controllers to your domain name.
3. Update ansible user to exouser/ubuntu.
4. Update ansible password to passphrase.
5. Uncomment the last line and put the path to your public key.


Below is the file we had after updating all the details.

```
[controllers]
js2-153-91.jetstream-cloud.org

[agents]
js2-153-91.jetstream-cloud.org

[rke_cluster:children]
controllers
agents

[all:vars]
ansible_ssh_port=22
ansible_user='exouser'
ansible_user_password=''
ansible_ssh_extra_args='-o StrictHostKeyChecking=no'
ansible_ssh_private_key_file=/Users/pramodbhakta/.ssh/id_rsa
```

3. Open a terminal in the cloudman-boot folder. Create a virtual environment and activate it.

```
python -m venv cust-dev
source cust-dev/bin/activate
pip install ansible
```

And run the ansible playbook.

```
ansible-playbook -i inventory/sample.ini  playbook.yml  
```


This will set up Helm, Rancher, cloudmon. It also setups Kubernetes secrets, and certificate setup.You should get the output something similar to this:

<img width="1149" alt="cloudman boot" src="https://user-images.githubusercontent.com/84340281/166464921-ab356138-8b47-43d9-acab-048c3e9a377c.png">


4. Setting up rancher

Login to the Jetstream VM. Run the below commands
```
helm repo add rancher https://releases.rancher.com/server-charts/stable
```
```
kubectl create namespace cattle-system
```
```
helm repo update
```
And finally:

** Replace the hostname with your hostname, email with your email.**
```
helm install -n cattle-system rancher rancher/rancher --set hostname=<HOSTNAME> --set ingress.tls.source=letsEncrypt --set letsEncrypt.email="<email_add> --set letsEncrypt.environment="production" --set letsEncrypt.ingress.class=nginx --version 2.5.5
```

You should get the below output:

<img width="653" alt="rancher output" src="https://user-images.githubusercontent.com/84340281/166465113-d0cc24b5-8933-43ad-9ef6-6eeb82c656d3.png">


Wait for sometime for the cluster to be started.

4.2 Checking if everything is setup. After you run the below command you should see everything in running and completed state.

4.3 Accessing the rancher from the browser:
After type in below command you should see inginx-ngress-controller with a type Load balancer. Get the node ports starting >30000.

kubectl get services  -n ingress-nginx

Try to access the URL https://your-domain-name:nodeport

Known issue

There is a good chance that you get a certificate error when you try to access the URL. One fix is to install ingress-nginx-controller again.

Run the below commands to remove ingress-nginx.

 helm delete ingress-nginx -n ingress-nginx
**Wait till all the resources of ingress-nginx are deleted. You can continuously ping with the below command to check if there are any resources available. **

kubectl get all -n ingress-nginx

And run the below command to install ingress-nginx

kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml
** Wait till all the services are up of ingress-nginx. You can continuously check using the same command. **

kubectl get all -n ingress-nginx

Now again find the node port using the above command. The node port might change since we re-installed the nginx-ingress service.

![nginx](https://user-images.githubusercontent.com/84340281/166465319-8da7c37d-c982-4bed-bd6e-55257697b06f.png)


Try to access the URL again https://domainname:nodeport
Our rancher is live on: https://js2-154-102.jetstream-cloud.org:32573/

Lastly, Create password and you are ready to setup kubernetes cluster.
Note: The username will be 'admin'.
kubectl get all --all-namespaces


## Custos Attaching Volumes to Worker Nodes

Step 0 - Create mount point directories

sudo mkdir /bitnami
sudo mkdir /bitnami/mysql
sudo mkdir /bitnami/postgresql
sudo mkdir /hashicorp
sudo mkdir /hashicorp/consul

Step 1 - Change /etc/fstab

sudo vi /etc/fstab
![WIki2 SS 1](https://user-images.githubusercontent.com/84340281/166463446-6b4caf4b-3dc4-4d89-a211-aa83a0f21574.jpg)


Step 2 - Check if drive is present

sudo fdisk -l

Step 3 - Unmount drive

sudo umount /media/volume/sdb
sudo umount /media/volume/sdc
sudo umount /media/volume/sdd

Step 4 - Mount drive to path changed in /etc/fstab

sudo mount -o noatime /dev/sdb /bitnami/mysql
sudo mount -o noatime /dev/sdc /bitnami/postgresql
sudo mount -o noatime /dev/sdd /hashicorp/consul

Step 5 - Check if the volume is attached to the mount point directory set in Step 0

df -h

Step 6 - Restart the system at the end

sudo reboot

![Part 2 last screenshot](https://user-images.githubusercontent.com/84340281/166463586-033504e9-dd60-4680-ace9-80fa075a6444.jpeg)


## Setting up Kubernetes cluster using Rancher

Goal: Setup a master-worker K8s cluster using Rancher.

Prerequisites: We need 3 VM's. (To be on safer side, anything above 8GB RAM should be sufficient).

Now that we installed Rancher in Step-1. We will setup the Kubernetes cluster from the Rancher UI.

**1. Setting up etcd, worker and master. (First VM).**

1.Login to your Rancher dashboard. Click on Add Cluster at the top of the page.
2.Select existing nodes.
3.Give any Cluster Name of your choice and keep everything as default.
4.Click Next.
5.For the Node Role, select etcd, control plane and worker and click on advanced options. (Very Important)
6.Enter the public IP address on any one VM and give a node name. You can ignore the field Node Internal address.

<img width="1171" alt="Setting up etcd, worker and master" src="https://user-images.githubusercontent.com/84340281/166452871-a302d54e-6875-487c-b14f-7a12777688e0.png">

7.Now, copy the command and run this command on the VM whose IP address you mentioned.
8.After a minute you should get a message. Node registered.
Wait for 5-10 mins. You should see the cluster to be in Active state.

<img width="723" alt="Cluster" src="https://user-images.githubusercontent.com/84340281/166454167-dee5860c-db87-4a54-958f-93d1b848915d.png">


So, we have one master and one worker pointing to the same node.

2. Setting up the remaining workers.

1.Now, on the home screen click on three dots of the cluster you setup. Click on Edit.

<img width="1247" alt="Cluster Remaining" src="https://user-images.githubusercontent.com/84340281/166454731-4cfbd647-73bc-488d-b360-e51fb59d0a6d.png">


2.Go to the bottom. And now select worker as Node role and update the IP address of a different VM. This VM will act as a worker node.


<img width="1174" alt="IP" src="https://user-images.githubusercontent.com/84340281/166455215-95647491-8db2-4691-a08e-32c2014cdbc4.png">


Copy the command again and run this on the VM (whose IP address we mentioned above).
Repeat the above steps for the third VM. Your final dashboard should look something like this.

<img width="1242" alt="Final Dashboard" src="https://user-images.githubusercontent.com/84340281/166455354-76c00c30-0e43-4388-b1c6-2d0f9a67bda5.png">

Now, before proceeding to the next steps. You need to create 3 partitions to all the VM's for setting up the Databases. Here is a nice write up from Team CloudElves. Please follow that to attach volumes before proceeding to the next step.

Known Issues:

If the first node has only etcd and control planes as roles. There are some DNS issues. This node was not able to resolve the domain name.

![known issue](https://user-images.githubusercontent.com/84340281/166455439-f53285a5-e43d-4788-8b2a-4bacfabd3510.png)


I was trying different combinations and observed that If I create the first node as all control,etcd and worker there is no such DNS isssue. I don’t know why this is working..:) The issue might be that when resolving the domain name to IP address it is only looking in the kubernetes DNS and not the global DNS. If you found a fix, please comment on this Issue-54.





