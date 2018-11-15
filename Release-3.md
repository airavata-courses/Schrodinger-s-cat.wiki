# Foodcode scaling architecture
- We have used docker swarm to achieve fault tolerance, load balancing, elasticity, and high availability.

### Quick Links
- View our scaled up cluster: http://149.165.170.239:8080
## What all achieved?
- Fault Tolerance
- High Availability
- Load balancing, service discovery achieved in the older releases.

### Tool used to measure throughput and efficiency of the project: JMeter

## Fault tolerance
- We have specified _the on-failure: restart_ as the policy for each container. When our container is deployed in the swarm, and it faces an issue or crashes due to the error, it is restarted and added to the swarm by docker swarm.

## Load Balancing
- Docker swarm uses a round-robin approach to balance the traffic between the all the replicas. As of this writing, we have three replicas of each microservice running on two nodes. 
- Below mentioned diagrams show our throughput and efficiency.

## Elasticity
- AutoScaling is not attained here as all the replicas created and run by docker. Therefore all the containers are always up and running. This makes the system highly available, but if the demands overflows the processing power of the replicas, our setup cannot scale itself up yet.

## High Availability 
- Our application is highly available for the end user. As each microservice has multiple replicas running on two nodes, our system can handle 4000 simultaneous requests before breaking.

## Our system
- Our current system
 ![Current Replications ](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/current%20replications.jpeg)


## Load testing
### Login and view all attributes Microservices
- Throughput: login and retrieve all attributes does not break at 4000 samples.
![Login load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/loginhighestop.png)
- ![Login load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_login100.png)
- ![Login load for 1000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_login5000.png)
- ![Login load for 5000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_login1000.png)

### Python Search Microservice
- Throughput: Search feature breaks at 4000 samples.
![Login load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/searchhighestop.png)
- ![Search load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_python100.png)
- ![Search load for 1000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_python1000.png)
- ![Search load for 5000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_python3000.png)

### Python Search Microservice
- Throughput: Front End feature faces some lag at 4000 samples.
![Login load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/frontendhighestop.png)
- ![FrontEnd load for 100 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_React100.png)
- ![FrontEnd load for 1000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_React1000.png)
- ![FrontEnd load for 5000 pings](https://github.com/airavata-courses/Schrodinger-s-cat/blob/release3/Graph%20Results_React3000.png)