Installing the project using Kubernetes:
1. Enable Kubernetes in docker settings
2. Install minikube
3. install kubectl
4. In a bash command line do the following (open another terminal window wherever needed):
&nbsp;&nbsp;4.1. git clone https://github.com/airavata-courses/epsilon.git docker-common
&nbsp;&nbsp;4.2. git checkout homework2-release-docker-common
&nbsp;&nbsp;4.3. cd docker-common
&nbsp;&nbsp;4.4. minikube start
&nbsp;&nbsp;4.5. ./kubermaker.sh (if this doesn't run, please give this file +x permission)
  &nbsp;&nbsp;4.6. minikube tunnel
5. Install artillery io on your machine - [Artillery](https://www.artillery.io/docs/guides/guides/command-line)
6. In another bash terminal do the following:
  &nbsp;&nbsp;6.1. cd docker-common
  &nbsp;&nbsp;6.2. cd load_test_scripts
  &nbsp;&nbsp;6.3. artillery run --output user-testing.json {file of your choice from the folder}
  &nbsp;&nbsp;6.4. artillery report user-testing.json