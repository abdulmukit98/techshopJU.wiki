[Final Version] (https://github.com/abdulmukit98/techshopJU/blob/main/TechshopJU_SRS.pdf)

## Introduction

From the beginning of civilization, man is trying to develop science and technology to reduce effort. In this way human invented difference device and tools for the betterment of life. Invention of electricity make our life dynamically upgraded. Diference electronic component is used to work in a integrated platform. Internet of things make the life better. In this project we create an e-commerce site to make these component avail to users doorstep.

### Purpose

Basic purpose of TechshopJu is to make electronic component such as Arduino, Raspberry pi, NodeMCU, available to remote users. So that they can make their own Iot environment themselves.

### Intended Audience
This system audience may vary in different form. Typical audience are:
* Developers / Admin
* Project Manager
* Tester
* General User

### Intended Use
* **Developers:** Developers are the team that organize the overall management of the project. As user's requirement the create create the interface of the projects, make it effective and perform future maintenance.
    
* **Project Manager:** Product manager communicate with business analyst and configure the requirements of the products. 
        
* **Tester:** In each iteration of software development life cycle, after developer developer a version of the product, tester perform test in the product and check the functionality of the products.
    
* **General User:** General user are the end-user of the software. They use the SRS to specify what they need the developer to do. They use the final outcome of the software and get benefited from it.


### Product Scope
Basically this is Mobile application e-commerce system. We build this application in android framework for the availability of most of the users.<br>
Benefits of this application are:
* User can order product from online.
* User can monitor latest information of products.
* User can search for a product
* User can order their PCB.

Objective of this application are:
* Inspire user to develop Internet of Things projects.
* Simplify user's daily work.

Risk Definition
* Product is lost in the shipment
* User provide an incorrect PCB schematic.
* User authentication interrupt.



## Overall Description
We are going to build an e-commerce mobile platform inspired from techshopbd.com. Initially user need to authenticate this application. The Login page appear for users verification. If user dont hava an account, they can create one in the create\_account section.
<br>
After successful authentication, user is redirected to product catalogue. It display a list of product along with Image and Price. By clicking in the product item, user will send to Product\_Detail\_Activity where he can place order of the product.
<br>
User can also save a product to wish list \& cart for future reference. User can also order PCB for his project int the PCB section
<br>
If Admin is logged in, He will go to CURD section where he can
* add a product
* view catalogue
* update product information
* remove a product from database

Firebase is used to govern the database of this project.


### User Classes and Characteristics
Different kind of use can use this app.

* Students of Computer Science or Electrical Department for performing his projects.
* It firm executive.
* Research Assistant in IoT fields.
* General use who is interested to make his home smart.

### Operating Environment
* Operating System: Windows, Linux, Mac
* Database: Firebase
* Platform: Android

### Constraints
* We have to develop the application in Java language.
* The system must operate clearly in users environment (Android).
* We have to finish this project within January 2022
\end{itemize}

### Assumptions
* User can read and write in English
* User must have internet access to get data from cloud.
* User must be familiar in operating android application.









