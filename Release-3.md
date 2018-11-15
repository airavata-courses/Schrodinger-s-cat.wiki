# Foodcode scaling architecture
- We have used docker swarm to achieve fault tolerance, load balancing, elasticity, and high availability.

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
## Load testing
### Login and view all attributes Microservices

