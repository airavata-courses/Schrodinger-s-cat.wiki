# FoodCode.com
* Course Project for CSCI-B656 Science Gateway Architecture.
* Team members: [Nawaz](https://www.linkedin.com/in/nawazhk/), [Prashanth](https://www.linkedin.com/in/prashanth-swargam-pswargam/) and [Soumya](https://www.linkedin.com/in/jlsoumya/)

### Our Idea behind this project was : 
* We have created an online catalog website for searching and adding recipes. Our motivation to create this application was the lack of an online directory of recipes. Moreover, users in our portal can be our friends, family members and everyone around, add their recipes as per cuisine genre.
* Often, we do not have hours of time to cook. Especially being a student, either we are in a hurry to cook or we may not have as many ingredients available with us. For such scenarios, we need recipes that can be prepared in less time, utilizing only the available resources.

### Functionality Provided
* Users can create their account in the website and search for any particular recipe filtering them on the basis of time needed to prepare and ingredients used.
* Users can register into the website to create new recipes.
* Registered users can see their account details which will include their personal details along with the number of recipes they have added.
* Guest users can search for recipes that have already been added by other users but cannot add recipes.
* Users can also see all the user details who have an account in the website.


# Architecture

# Implementation

# How to set it up

# Evolution of FoodCode.com
## Project 1
## Project 1
As part of project 1, we analysed the functionality and designed a system with three microservices. Three mircoservices are namely search service, login service and node service.
* Search Service:\n
The search service will handle all the search requests from the user. This is developed in python using django rest framework. This microservice will store all its data into a database called "searchDb". searchDb is a postgres database. We have used physical ip addresses of machine to establish connection between searchservice and database.
* Login Service: \n
The login service will handle all the login and signup requests from the user. This is developed in java using JPA and hibernate frameworks. This microservice will store all its data into another database called "loginDb". loginDb is a postgres database. We have used physical ip addresses of machine to establish connection between searchservice and database.
* Node Service:\n
The Node service is used to route the requests among microservices. Any request from user interface manipulated by node microservice. It is also responsible for routing the requests among microservice. This microservice is developed in javascript language using ExpressJs frame work.

