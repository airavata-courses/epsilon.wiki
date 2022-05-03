Log in to the instance where you were assigned a public domain. (public domain of the VM)


1. Setting up SSH:

Copy the public key from your local machine to authorized keys in your remote machine.

```
To find the public key of your machine type in the below command

cat ~/.ssh/id_rsa.pub

Paste the content to the authorized keys file on your remote. (Run this on your remote machine)

vi ~/.ssh/authorized_keys

Paste the public key
```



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
kubectl create namespace cattle-system
helm repo update
```
And finally:

```
 Replace the hostname with your hostname, email with your email.
helm install -n cattle-system rancher rancher/rancher --set hostname=<HOSTNAME> --set ingress.tls.source=letsEncrypt --set letsEncrypt.email="<email_add> --set letsEncrypt.environment="production" --set letsEncrypt.ingress.class=nginx --version 2.5.5
```

You should get the below output:

<img width="653" alt="rancher output" src="https://user-images.githubusercontent.com/84340281/166465113-d0cc24b5-8933-43ad-9ef6-6eeb82c656d3.png">


Wait for sometime for the cluster to be started.

4.2 Checking if everything is setup. After you run the below command you should see everything in running and completed state.

```
kubectl get all --all-namespaces
```

4.3 Accessing the rancher from the browser:
After type in below command you should see inginx-ngress-controller with a type Load balancer. Get the node ports starting >30000.

```
kubectl get services  -n ingress-nginx
```

Try to access the URL https://your-domain-name:nodeport

Known issue

There is a good chance that you get a certificate error when you try to access the URL. One fix is to install ingress-nginx-controller again.

Run the below commands to remove ingress-nginx.

```
 helm delete ingress-nginx -n ingress-nginx
**Wait till all the resources of ingress-nginx are deleted. You can continuously ping with the below command to check if there are any resources available. **
kubectl get all -n ingress-nginx
```

And run the below command to install ingress-nginx

```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.44.0/deploy/static/provider/cloud/deploy.yaml
** Wait till all the services are up of ingress-nginx. You can continuously check using the same command. **

kubectl get all -n ingress-nginx
```

Now again find the node port using the above command. The node port might change since we re-installed the nginx-ingress service.

![nginx](https://user-images.githubusercontent.com/84340281/166465319-8da7c37d-c982-4bed-bd6e-55257697b06f.png)


Try to access the URL again https://domainname:nodeport
Our rancher is live on: https://js2-154-102.jetstream-cloud.org:32573/

Lastly, Create password and you are ready to setup kubernetes cluster.
Note: The username will be 'admin'.
kubectl get all --all-namespaces
