Login to the instance where you were assigned a public domain. (public domain of the VM)


1. Setting up SSH:

Copy the public key from your local machine to authorized keys in your remote machine.

To find the public key of your machine type in the below command
cat ~/.ssh/id_rsa.pub
Paste the content to the authorized keys file on your remote. (Run this on your remote machine)
vi ~/.ssh/authorized_keys
<paste the public key>


2. Configuring cloudmon

Download and extract the modified cloudmon code from this file: (Provided by Isuru)
https://airavata.slack.com/files/U030JR7JXDF/F03CA28HZ6J/cloudman.zip


Modify the sample.ini file present in the Inventory/sample.ini
Update the agent to your domain name.
Update the controllers to your domain name.
Update ansible user to exouser. (If instance is created from Exosphere)
Update ansible password to passphrase.
Uncomment the last line and put the path to your public key.


Below is the file we had after updating all the details.


[controllers]
js2-154-102.jetstream-cloud.org

[agents]
js2-154-102.jetstream-cloud.org

[rke_cluster:children]
controllers
agents

[all:vars]
ansible_ssh_port=22
ansible_user='exouser'
ansible_user_password='LUKE AWN CRAM SHOE GIRL BOOT HERO EVIL OWLY WOK YEAH'
ansible_ssh_extra_args='-o StrictHostKeyChecking=no'
ansible_ssh_private_key_file=/Users/chowtagowtham/.ssh/id_rsa