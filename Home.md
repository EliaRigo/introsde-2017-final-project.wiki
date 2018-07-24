# Introsde-2017-final-project Documentation

## Repository Information
This is the documentation for the final project of the course "Introduction to Service Design and Engineering 2017/2018" University of Trento. 

## About Project Author
Elia Rigo - 190487

## Project description
The aim of the project is to develop
In summary, the scope of this project is to develop an application for the Municipality of Trento. With this Web Service it is possible to:
* Understand what are citiezens preferences of their citizens
* Promote activities related to popular preferences 
* Improving the general well being of the town

## Project composition
This project is composed of 4 Web Service and 1 Console Application, it follow the description of every package:

* **dsl** - _Data Service Layer_: responsible for handling all data related requests. Mainly, services in
this layer include, persistence and data retrival. The data services layer sits on top of
internal databases and external data sources in order to provide data to all other modules in
the application. The database used is **SQLite**

* **blsl** - _Business  Logic Services  Layer_: this layer is responsible for all kinds of data manipulations,
decision making, calculations, reminders sending, items recommendation decisions, etc. This
layer receives requests from layers above (Process Centric Layer in particular for our business), it gets the needed data from the layer above (Data Service Layer) and processes them to send results back to the Process Centric Layer)

* **pcsl** - _Process Centric Layer_: these layer serves all requests coming directly from users (console application). The process centric services are the gateway to all other modules/services in an application contex

* **asl** - _Adapter Service Layer_: these services link the application to the outside world in terms of data. This layer extracts, fetches data from various different data sources. In particular for my Web Service I decided to move the Suggestion part in this Layer since a futher improvement could be the integration of external application like: weather forecast, external booking site (eventbrite, one-ticket, meetup, etc.) to better improve the suggestion.

**Note**: For this Web Service I choose that the user can not "dialogue" directly to the Data Service Layer, but every call is managed by Process Centric Layer, this guarantee design flexibility, security, and scalability.