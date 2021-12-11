# Airline Management System

## ABSTRACT



This project on Airline Management System is the automation of the registration process of the airline's system. The system provides information like passenger’s information, flight information, list of all passengers, it allows storing and retrieving data related to the airline industry and making transactions related to air travel, etc. The system also allows us to add records when a passenger reserves a ticket. For data storage and retrieval we use MySQL Database. It enables us to add any number of records to our database. The project “Airline Management System” comprises of a large number of flights that belong to a particular airline. The system we have implemented manages different objects viz.
·       Airline
·       Airline Employees
·       Customers/Traveller
Each of these accesses a database schema that has corresponding tables.


Language Used -  Java Core 
Concept Used - Swing
Database Used - MySQL

## CHAPTER 1- INTRODUCTION
Airline Management System is the administration of airports and airlines. It includes the activities of setting the strategy of airports to gather and provide information on airline commercial and operational priorities. It covers a broad overview of airline management. It is also studied as a branch of study that teaches management of airports and airlines. This provides a broad overview of the airline industry and creates awareness of the underlying marketing, financial, operational, and other factors influencing airline management. This study provides information on airline commercial and operational priorities, along with teaching the key characteristics of aircraft selection and the impact of airport decision-making. It provides some amount of automation in airlines management and helps airline systems in making their business more efficient. An added attraction for their potential customers.  It will also show the attitude of the management that they are aware of the newly introduced technology and ready to adopt them.
### 1.1Problem Definition

This project on Flight Management System is the automation of the registration process of the airline system. The system is able to provide much information like passenger’s details, flight details, and booking details. The system allows us to add records when a passenger reserves a ticket. It also allows to delete and update the records based on passenger’s requirements. For data storage and retrieval we use the MySQL database. It enables us to add any number of records in our database from the frontend which is Java core. Any changes made in the front end will be reflected at the backend.

### 1.2 Need 
Electronically handling of flight’s record to enhance the accuracy, flexibility, reliability and to remove the human’s error. An airline provides air transport services for passengers, generally with a recognized operating. To provide accurate information about the addition, deletion, and modified record. To provide, efficient, accurate, reliable, fast, and robust structure that can handle any number of records. The global airline industry continues to grow rapidly, but consistent and robust profitability is elusive. Measured by revenue, the industry has doubled over the past decade, from US$369 billion in 2004 to a projected $746 billion in 2014, according to the International Air Transport Association(IATA). Much of that growth has been driven by low-cost carriers(LCCs), which now control some 25 percent of the worldwide market and which have been expanding rapidly in emerging markets; growth also came from continued gains by carriers in developed markets, the IATA reported. Yet profit margins are still low, less than 3 percent overall. In the commercial aviation sector, just about every group in the aviation industry chain—airports, airplane manufacturers, jet engine makers, travel agents, and service companies, to name a few—turns a profit. It is seemingly ironic that the airline companies that actually move passengers from one place to another, the most crucial link in the chain, struggle to make a profit.
A few factors that direct us to develop a new system are given below -:
* Faster System
* Accuracy
* Reliability
* Informative
* Reservations and cancellations from anywhere to any place
 

## CHAPTER 2- REQUIREMENTS

### 2.1 Software Requirement Specifications 
1. Operating System Front End Back End Server Documentation: Windows 10
1. Frontend Software: Java NetBeans 8.2: JDK 8
1. Backend Software: MySQL


## CHAPTER 3

### ENTITY RELATIONSHIP DIAGRAM
	
An entity-relationship (ER) diagram is a specialized graphic that illustrates the interrelationships between entities in a database. ER diagrams often use symbols to represent three different types of information. Boxes are commonly used to represent entities. Diamonds are normally used to represent relationships and ovals are used to represent attributes. If the application is primarily a database application, the entity-relationship approach can be used effectively for modeling some parts of the problem. The main focus in ER modeling is the Data Items in the system and the relationship between them. It aims to create a conceptual scheme for the Data from the user’s perspective. The model thus created is independent of any database model. The ER models are frequently represented as ER diagrams. Here we present the ER diagram of the above-mentioned project.




 
## CHAPTER 4
### 4.1 SCHEMA DIAGRAM
A database schema is the skeleton structure that represents the logical view of the entire database. A database schema defines its entities and the relationship among them. It contains a descriptive detail of the database, which can be depicted by means of schema diagrams. It defines how the data is organized and how the relations among them are associated. It formulates all the constraints that are to be applied on the data.
A database schema defines its entities and the relationship among them. It contains a descriptive detail of the database, which can be depicted by means of schema diagrams. It’s the database designers who design the schema to help programmers understand the database and make it useful.
 
A database schema can be divided broadly into two categories −
* Physical Database Schema − This schema pertains to the actual storage of data and its form of storage like files, indices, etc. It defines how the data will be stored in secondary storage.
* Logical Database Schema − This schema defines all the logical constraints that need to be applied on the data stored. It defines tables, views, and integrity constraints.



## CHAPTER 5
### IMPLEMENTATION
### 5.1 Backend Implementation 
### MYSQL
MySQL is an open-source relational database management system (RDBMS).  A relational database organizes data into one or more data tables in which data types may be related to each other; these relations help structure the data. SQL is a language programmers use to create, modify and extract data from the relational database, as well as control user access to the database. In addition to relational databases and SQL, an RDBMS like MySQL works with an operating system to implement a relational database in a computer's storage system, manages users, allows for network access and facilitates testing database integrity and creation of backups. 
 
### Table cancellation:
`create table cancellation(pnr_no varchar(10), cancellation_no varchar(10), cancellation_date DATE, fli_code varchar(15));`
### Table flight:
`create table flight(f_code varchar(10), f_name varchar(20), src varchar(30), dst varchar(30));`
### Table login:
`create table login(username varchar(20), password varchar(20));`
### Table passenger:
`create table passenger(pnr_no varchar(10), address varchar(30), nationality varchar(15), name varchar(20), gender varchar(10), ph_no varchar(15), passport_no varchar(20), fl_code varchar(10));`
### Table payment:
`create table payment(pnr_no varchar(10), ph_no varchar(15), cheque_no varchar(15), card_no varchar(20), paid_amt varchar(10), pay_date DATE);`
 
### Table reservation:
`create table reservation(pnr_no varchar(10), ticket_id varchar(10), f_code varchar(10), jny_date DATE, jny_time varchar(10), src varchar(20), dst varchar(20));`
### Table sector:
`create table sector(flight_code varchar(20), capacity varchar(10), class_code varchar(5), class_name varchar(20));`
 
## 5.2 Frontend Implementation
### Java Core
Core Java is the part of the Java programming language that is used for creating or developing a general-purpose application. It uses only one tier architecture that is why it is called a ‘stand-alone’ application. Core java programming covers the swings, socket, awt, thread concept, collection object, and classes.
### Swings
Swing is a GUI widget toolkit for Java. It is part of Oracle's Java Foundation Classes (JFC) – an API for providing a graphical user interface (GUI) for Java programs. 
Swing provides a look and feels that emulates the look and feel of several platforms, and also supports a pluggable look and feel that allows applications to have a look and feel unrelated to the underlying platform. It has more powerful and flexible components than AWT. In addition to familiar components such as buttons, check boxes and labels, Swing provides several advanced components such as tabbed panel, scroll panes, trees, tables, and lists.

