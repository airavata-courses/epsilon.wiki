# Epsilon

## Project Overview

This project provides a user interface to view the Reflectivity plots for various regions in the US for a given Date and Time and plots for NASA MERRA Data Exploration. It asks the users to select between which data they want to visualiZe (Nexrad or NASA) It allows users to login with their Google account and search history for each user is maintained for faster data retrieval of recent searches. It makes use of distributed systems architecture containerized using Docker dealing with Micro-services written in different programming languages.

### Tech Stack Used:
1. Front-End: React.JS
2. Back-End: Java, Python, JavaScript (Node.js)
3. Database: MongoDB, PostgreSQL, Redis 
4. CI/CD: Circle CI, Kubernetes, Docker
5. Others: Apache Kafka


## Architecture Diagram

![](https://github.com/airavata-courses/epsilon/blob/homework3-docker-comp-feature/ads%20architecture%20new.jpeg)

## Steps to Run the Project:
Simply click on [this](http://epsilon.pbrmtech.co.in/) button
#### All dependencies stated above should be installed before performing the below steps

1. Create a folder named - epsilon <br/>
&nbsp;&nbsp; 1.1 Open a terminal in the folder created above and run the commands below<br/>
2. Run "git clone https://github.com/airavata-courses/epsilon.git docker" <br/>
&nbsp;&nbsp; 2.1 Run "cd docker" <br/>
&nbsp;&nbsp; 2.2 Run "git checkout homework1-release-docker-comp" <br/>
3. Open Docker Desktop
4. Run "docker-compose up --build -d reactui" <br/>
5.  For mac & Linux: Run "sh migrate.sh" <br/>
For Windows, open git bash in the same folder and then Run "sh migrate.sh" <br/>
Note: React UI takes time to load all resources from the docker image. Please wait for 5 minutes after this step before going to the next step.
6. After completing the above steps <br/>
[Click on this to use Epsilon](http://localhost:20001/)


## Dependencies needed to clone the entire project
1. MongoDB - Running on Port 27017
2. Conda - https://anaconda.org/conda-forge/arm_pyart
3. PostgreSQL - Running on Port 5432
4. Redis - Running on Port 6379

# Please note the recommended way to run the project is through Docker Compose mentioned above.

## Steps to replicate the Project:

1. Create a folder - epsilon <br/>
&nbsp;&nbsp; 1.1 Open a terminal in the folder created above and run the commands below </br>
2. git clone https://github.com/airavata-courses/epsilon.git ui-react <br/>
&nbsp;&nbsp; 2.1 cd ui-react <br/>
&nbsp;&nbsp; 2.2 git checkout homework1-release-ui-react <br/>
&nbsp;&nbsp; 2.3 npm install <br/>
&nbsp;&nbsp; 2.4 npm start <br/>
3. git clone https://github.com/airavata-courses/epsilon.git epsilon-api-gtw <br/>
&nbsp;&nbsp; 3.1 cd epsilon-api-gtw <br/>
&nbsp;&nbsp; 3.2 git checkout homework1-release-api-gtw <br/>
&nbsp;&nbsp; 3.3 npm run prod <br/>
4. git clone https://github.com/airavata-courses/epsilon.git msvc-node <br/>
&nbsp;&nbsp; 4.1 cd msvc-node <br/>
&nbsp;&nbsp; 4.2 git checkout homework1-release-msvc-node <br/>
&nbsp;&nbsp; 4.3 npm run prod <br/>
5. git clone https://github.com/airavata-courses/epsilon.git msvc-python <br/>
&nbsp;&nbsp; 5.1 cd msvc-python <br/>
&nbsp;&nbsp; 5.2 git checkout homework1-release-msvc-python <br/>
&nbsp;&nbsp; 5.3 pip install requirements.txt <br/>
&nbsp;&nbsp; 5.3 python manage.py runserver <br/>
6. git clone https://github.com/airavata-courses/epsilon.git msvc-users <br/>
&nbsp;&nbsp; 6.1 cd msvc-users <br/>
&nbsp;&nbsp; 6.2 git checkout homework1-release-msvc-users <br/>
&nbsp;&nbsp; 6.3 npm run prod <br/>
7. git clone https://github.com/airavata-courses/epsilon.git msvc-java <br/>
&nbsp;&nbsp; 7.1 cd msvc-java <br/>
&nbsp;&nbsp; 7.2 git checkout homework1-release-msvc-java <br/>
8. git clone https://github.com/airavata-courses/epsilon.git docker-compose <br/>
&nbsp;&nbsp; 8.1 cd docker-compose <br/>
&nbsp;&nbsp; 8.2 git checkout homework1-release-docker-compose <br/>