Installing the project using Kubernetes:
1. Enable Kubernetes in docker settings
2. Install minikube
3. install kubectl
4. In a bash command line do the following (open another terminal window wherever needed):<br/>
&nbsp;&nbsp;4.1. git clone https://github.com/airavata-courses/epsilon.git docker-common<br/>
&nbsp;&nbsp;4.2. git checkout homework2-release-docker-common<br/>
&nbsp;&nbsp;4.3. cd docker-common<br/>
&nbsp;&nbsp;4.4. minikube start<br/>
&nbsp;&nbsp;4.5. ./kubermaker.sh (if this doesn't run, please give this file +x permission)<br/>
  &nbsp;&nbsp;4.6. minikube tunnel<br/>
5. Install artillery io on your machine - [Artillery](https://www.artillery.io/docs/guides/guides/command-line)
6. In another bash terminal do the following:<br/>
  &nbsp;&nbsp;6.1. cd docker-common<br/>
  &nbsp;&nbsp;6.2. cd load_test_scripts<br/>
  &nbsp;&nbsp;6.3. artillery run --output user-testing.json {file of your choice from the folder}<br/>
  &nbsp;&nbsp;6.4. artillery report user-testing.json<br/>