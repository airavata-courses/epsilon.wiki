# Epsilon

## Project Overview

This project provides a user interface to view the Reflectivity plots for various regions in the US for a given Date and Time and plots for NASA MERRA Data Exploration. It asks the users to select between which data they want to visualize (Nexrad or NASA) It allows users to login with their Google account and search history for each user is maintained for faster data retrieval of recent searches. It makes use of distributed systems architecture containerized using Docker dealing with Micro-services written in different programming languages.

## Tasks:

* Data Ingestion, Conversion & Storage of NASA MERRA Data
* Used messaging queue with support for multiple consumers
* Containerized each microservice using Docker
* Able to trigger builds and live deployments through GitHub
* Used Kubernetes to manage the deployments of our containers
* Deployed our system on Jetstream2

## Tech Stack Used:
1. Front-End: React.JS
2. Back-End: Java, Python, JavaScript (Node.js)
3. Database: MongoDB, PostgreSQL, Redis 
4. CI/CD: Circle CI, Kubernetes, Docker
5. Others: Apache Kafka, Zookeeper


## Architecture Diagram

![](https://github.com/airavata-courses/epsilon/blob/homework3-docker-comp-feature/ads%20architecture%20new.jpeg)

## Flow
1. Push Commits to Github branches (CI/CD setup filtered for Release branches of hw3)
2. Circle CI configured on Specific branches will listen to the changes and will then do Docker build and Docker Push
3. Circle CI will do SSH on Master node and will trigger Kubernetes Scripts
4. Kubernetes will then deploy latest Images on the server

## Steps to Run the Project:
Simply click on [this](http://epsilon.pbrmtech.co.in/) button

## Steps to setup worker node on Jetstream

``` #!/bin/bash

sudo swapoff -a
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
systemctl status docker

sudo bash -c 'cat > /etc/docker/daemon.json <<EOF
{
   "exec-opts": ["native.cgroupdriver=systemd"],
   "log-driver": "json-file",
   "log-opts": {
   "max-size": "100m"
   },
   "storage-driver": "overlay2"
   }
   EOF'

sudo mkdir -p /etc/systemd/system/docker.service.d
sudo systemctl daemon-reload
sudo systemctl restart docker
systemctl status docker
sudo apt-get update && sudo apt-get install -y apt-transport-https curl
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
sudo bash -c "cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://apt.kubernetes.io/ kubernetes-xenial main
EOF"


sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl

sudo apt-mark hold kubelet kubeadm kubectl 
```

## Release Branches for Homework 3
API-GTW: hw3-release-api-gtw <br/>
MSVC-NASA: hw3-release-msvc-nasa-python <br/>
MSVC-PYTHON: hw3-release-msvc-python <br/>
MSVC-USERS: hw3-release-msvc-users <br/>
REACT-UI: hw3-release-ui-react <br/>
MSVC-NODE: hw3-release-msvc-node <br/>
MSVC-JAVA: hw3-release-java <br/>

## Solving the Thundering Herd Problem: Handle many concurrent requests!
Solution: Caching

We implemented this as a helper for the Kafka queue. 
Whenever a request hits the server a Redis key is created for the same and then it is pushed to the Kafka Queue for other services to process it.
If many similar requests come at the same time, they would simply read the state of the process from the Redis cache and start long polling on the frontend. This will basically help us to avoid the backend processing the same requests and delivering it via cache.
We had tested the caching system with the NEXRAD data as well and the results with caching on and off were published the Project 2. 
