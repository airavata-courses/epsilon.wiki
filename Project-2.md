Installing the project using Kubernetes:
1. Enable Kubernetes in docker settings
2. Install minikube
3. install kubectl
4. In a bash command line do the following (open another terminal window wherever needed):
  1. git clone https://github.com/airavata-courses/epsilon.git docker-common
  2. git checkout homework2-release-docker-common
  3. cd docker-common
  4. minikube start
  5. ./kubermaker.sh (if this doesn't run, please give this file +x permission)
  6. minikube tunnel
5. Install artillery io on your machine - [Artillery](https://www.artillery.io/docs/guides/guides/command-line)
6. In another bash terminal do the following:
  1. cd docker-common
  2. cd load_test_scripts
  3. artillery run --output user-testing.json {file of your choice from the folder}
  4. artillery report user-testing.json