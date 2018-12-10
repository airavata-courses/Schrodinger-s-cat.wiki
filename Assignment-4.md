# FoodCode.com
* Course Project for CSCI-B656 Science Gateway Architecture.
* Team members: [Nawaz](https://www.linkedin.com/in/nawazhk/), [Prashanth](https://www.linkedin.com/in/prashanth-swargam-pswargam/) and [Soumya](https://www.linkedin.com/in/jlsoumya/)

## Our Idea behind this project was :
* We have created an online catalog website for searching and adding recipes. Our motivation to create this application was the lack of an online directory of recipes. Moreover, users in our portal can be our friends, family members and everyone around, add their recipes as per cuisine genre.
* Often, we do not have hours of time to cook. Especially being a student, either we are in a hurry to cook or we may not have as many ingredients available with us. For such scenarios, we need recipes that can be prepared in less time, utilizing only the available resources.

## Functionality Provided
* Registered and guest users can create their account in the website and search for any particular recipe filtering them on the basis of time needed to prepare and ingredients used.
* Users can register into the website to create new recipes.
* Registered users can see their account details which will include their personal details along with the number of recipes with the recipe id's they have added.
* Guest users can search for recipes that have already been added by other users but cannot add recipes.
* Users can also see all the user details who have an account in the website.

# Architecture
## Number of Micro-services
* We have developed 5 micro-services to support the application. This enabled us to de-couple the code and implement scalability concepts.
* Each micro-service performs a specific task so that the system works efficiently providing high response to the user.
* Micro-services are:
* * Login and User Detail Management service: Developed in Java using Spring, Spring MVC, spring-boot, PostgresSql. Has SwaggerUI enabled. Provides stateless authentication to the user.
* * Front End : Developed in React JS. Light-weight and fluid in design. User session is maintained at the browser side.
* * Routing Server: Developed in NodeJS. This was a design decision to setup a routing server. There are two sets of databases to be updated on adding a recipe. This transaction is handled at the nodeJs server so that the client side processing is light weight and fast.
* * Search service: This service is implemented in django using postgresSql. This service manages all the recipe data. Stores them in the db and retrieves on demand by the user.
* * Registration Notifier: This service notifies the user on a successful user creation. This is developed on spring architecture as well however, this service is not exposed publicly, listening to the RabbitMq server as a consumer. It sends out an email to the user if the queue is populated with right key and email id.

## Napkin Diagram
* Initial idea to build the application.
* Insert image

## Architecture Diagram
* Architecture of deployed micro-services.
* Insert picture

## Deployment Diagram
* Current deployment on tacc.jetstream-cloud.org using kubernetes.
* Pods with same color run on one service which spans across multiple nodes.
* Pods are created using deployments. Deployments create replicaSets which in turn create pods.
* This enables rolling updates and roll-back in case of faulty updates.
* All the deployment is taken care by jenkins. Unless there is a failure on deployment, developer does not interferes into the cluster.

# Implementation

# How to set it up

## Automated setup.
This application is configured with one click deployment. Please open the [git repository](https://github.com/airavata-courses/Schrodinger-s-cat) and change the branch to "releaseBranch_Assignment4". A commit to any file in this branch will build the project from scratch. You access the application at this url.

## Manual setup
To setup this project,  a user will need a working kubernetes cluster and github cli. To install and setup a kubernetes cluster, please follow the instructions in [kubernetes official page](https://kubernetes.io/docs/setup/independent/create-cluster-kubeadm/). Once the kubernetes cluster is up and running, perform the following steps.
 * git clone https://github.com/airavata-courses/Schrodinger-s-cat.git
 * git checkout feature-login_authentication
 * kubectl create -f deployment-login-db.yaml
 * kubectl create -f service-login-db.yaml
 * kubectl create -f deployment-login.yaml
 * kubectl create -f service-login.yaml
 * git checkout feature-nodejs_server
 * kubectl create -f deployment-node-server.yaml
 * kubectl create -f service-node-server.yaml
 * git checkout feature-react_ui
 * kubectl create -f deployment-front-react.yaml
 * kubectl create -f service-front-react.yaml
 * git checkout feature-search_recipes
 * kubectl create -f deployment-search-db.yaml
 * kubectl create -f service-search-db.yaml
 * kubectl create -f deployment-search-server.yaml
 * kubectl create -f service-search-server.yaml
 * git checkout feature-smtp_rabbitmq
 * kubectl create -f deployment-smtp-rabbitmq.yaml
 * kubectl create -f service-smtp-rabbitmq.yaml
 * kubectl create -f deployment-smtp-consumer.yaml

# Evolution of FoodCode.com
## Project 1
As part of project 1, we analysed the functionality and designed a system with three microservices. Three mircoservices are namely search service, login service and node service.
* Search Service:
The search service will handle all the search requests from the user. This is developed in python using django rest framework. This microservice will store all its data into a database called "searchDb". searchDb is a postgres database. We have used physical ip addresses of machine to establish connection between searchservice and database.
* Login Service:
The login service will handle all the login and signup requests from the user. This is developed in java using JPA and hibernate frameworks. This microservice will store all its data into another database called "loginDb". loginDb is a postgres database. We have used physical ip addresses of machine to establish connection between searchservice and database.
* Node Service:
The Node service is used to route the requests among microservices. Any request from user interface manipulated by node microservice. It is also responsible for routing the requests among microservice. This microservice is developed in javascript language using ExpressJs frame work.

### Continuous Integration
We implemented this development practice to automate testing. As we are developing code regularly, we were also running test cases regularly to check if we are not overwriting the existing functionality. Travis CI eliminated this repeated work of testing code regularly. We developed travis code that would setup an environment similar to our production environment. Travis runs all the test cases and shows the results.

## Project 2

Though we have a working system with functionality, there were a good number of steps and requirements to be followed to get the system up and running Upon that, we deployed system manually after every development cycle. This will be a overhead for a person to build the system from scratch. Goals of this project are to achieve continuous depolyment, one click deployment and containerization.
### Continuos and one-click deployment:
We used jenkins to automate depolyment. Jenkins has good user community and functionality to expand its functionality using plug-ins. We implemented jenkins with one master and one slave configuration . These two hosts can be differentiated by labels. This was done to distribute services among several hosts. We have developed jenkins jobs and pipeline scripts specific to the microservice. These pipeline scripts will have stages. Each stage will do a part of the deployment. If all these stages works fine, the deployment is marked complete and successful. Each job will listen to commit events from github and build the mircoservice in the host specified by the labels.

### Containerization:
As we are using three different programming languages to develop microservices, each microservice had a set of installation requirements. Any host should satisfy all these requirements to run the microservice successfully. In order to avoid these installations, we containerized the applications. We developed docker containers specific to each application.All the installation requirements, startup steps are defined in the containers. These individual containers can be used to start the microservice.

However, initially we used the host's network to manage communication among these microservices. As the functionality grew, it became tedious to manage the cluster. We depended on host ip address for communication among containers. To avoid this complexity, we have used swarm cluster to deploy these containers as services in a docker swarm cluster. Swarm cluster has several network types with respective limitations. We have used swarm's overlay network. This kind of network will enable communication among the containers and its respective host. We implemented a swarm cluster with a two master swarm nodes in one cluster network. Swarm cluster has a dns service that managed the ip addresses of the containers. We have assigned a name to each of our service. This name will be discoverable by containers that are deployed in the same network.  

## Project 3:
In the previous implementation, we are running all our containers in their respective containers and each microservice has only one copy of the application serving the requests. Having only one copy will limit the capability of the functionality. In order to scale this application, we have used swarm's orchestrator. Swarm has facility to specify the physical definition of containers and total number of required replications. Physical definitions include cpu,memory, disk etc.We used this this facility of swarm to replicate services. All these containers will be identified by service name. Swarm distributes the load in round-robin fashion. We have conducted load tests on this setup using jemeter. We installed jmeter external to the cluster and conducted load tests. the results of load tests can be found in wiki page for project 3.
### Limitations:
As we are running load tests from a client which is installed on an external machine, not only capacity of container network, but also host network will have its effect on these results. For example, Four containers running which are capable of handling 4000 requests will result in 16000 requests on one host. If the capacity of host is less than 16000 requests, it will effect the capacity of these containers. A cloud specific solution should be implemented to reduce the dependency on hosts.

## Project 4:
 The goal of project 4 is to implement the above architecture in kubernetes. We have used one kubernetes - Several child nodes. This configuration will help in scaling the microservice. In this configuration, kubernetes master will run required cluster services and manages the replication of containers. Kubernetes master node will be responsible for maintaining the containers. If container (i.e., pod) goes offline, kubernetes master will bring up a new pod which is essentially the replica of old one.
We developed deployment and service files for each microservice. Deployment files consists of details of the docker image, replication factor and the label associated with the pod. Service files contains name of the service and selector. Selectors and labels will be used to map deployments and services.

# Major Issues:
## Maven build:
## Database Replication:
 This application uses database as containers. If we replicate these containers, they run as individual database load balanced by the orchestration framework. However, as per the needs of application, all these replicas should be in same state and share data. We have explored solutions to maintain state.
* The first solution uses on of the replica as master and other replica as slaves. If one of the master goes down,  one of the slaves will become master. All the insert and update requests will be handled by the master while slaves take care of read requests. Master will be responsible for updating the replica pods with the changes in data. 
* The second solution uses a storage server to share the data among pods. A storage server should be mounted on all the kubernetes nodes. In this approach, the performance of database pods is limited by peformance of the storage server.
* Various frameworks are  being developed in kubernetes to automate the scaling of databases. One such framework for postgrea database is "postgres operator". The current version of this framework is not stable. Developers are working on developing this framework.
## Jenkins Master-Slave configuration:
A Jenkins master node will need a successful ssh connection with its slave node to communicate. Though, ssh connection between ssh master and slave node works perfectly, jenkins master was unable to communicate with slave node. We have observed this issue when we used public keys and username/password for authentication