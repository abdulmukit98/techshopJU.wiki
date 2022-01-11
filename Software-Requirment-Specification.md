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

## Functional Requirements}
### Create Account
**As a new user,**  <
***
>
    \textbf{I want to} register an account to the system\\
    \textbf{so that} I can access the system.
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
        \item User have to input a his personal Gmail id, user name, contact no to register.
        
        \item Password must be at least 8 character along with letters and numbers and special character.
        
        \item After registration, user will redirect to product catalogue.
    \end{itemize}
    
    \textbf{Failure Criteria}
    \begin{itemize}
        \item User provide an invalid email.
        \item Password is failed to follow the criteria.
        \item User already have existing account on that email, redirect to login page. 
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    
    
\subsection{Login}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    \textbf{As a registered user,}\\
    \textbf{I want to} login to the system at first \\ \textbf{so that} I can view my dashboard.
    
    
    \textbf{Confirmation / Acceptance}   
    \begin{itemize}
        \item User have to input his registered mail, password.
        \item After verification, Dashboard view will be available to the user.
    \end{itemize}
    
    \textbf{Failure Criteria}
    \begin{itemize}
        \item User have slow network connection.
        \item Internet connection failed
        \item User give wrong id or password as input.
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\subsection{Admin CRUD}
    \textbf{As a admin,}\\
    \textbf{I want to} Add a new product, Read product from database, Update product information, and Delete a product
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
        \item After authentication, admin is redirected to add product page
        \item Admin input product name, price, product description, and Image of product.
        \item admin can view list of products in catalogue
        \item admin can update any info of product
        \item admin can remove a product from database.
    \end{itemize}
    
    \textbf{Failure Criteria}
    \begin{itemize}
        \item Admin input invalid price for the product.
        \item Communication error occurred.
        \item Admin has no internet access
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%


    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\subsection{Product Details}
     \textbf{As a user,} \\
    \textbf{I want to} go to product detail page where i can place order.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
        \item After clicking a product in the catalogue user is redirected to this page.
        \item User can pace order by clicking order button
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
        \item Connection interrupt.
        \item Product is not available anymore.
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    
    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\subsection{Order}

     \textbf{As an user,}\\ 
    \textbf{I want} to Order a product \\ 
    \textbf{so that} I can get it in my hand.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
        \item User need to provide his contact no , address, email, and other information.
        \item User need to choose payment methods (Cash-on-delevary / bkash)
    \end{itemize}
    
    
    \textbf{Failure criteria}
    \begin{itemize}
        \item User provide wrong address or contact no.
        \item User provide wrong Txn Id if he choose bKash
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    
    
\subsection{Order PCB}    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
     \textbf{As a user,}\\ \textbf{I want to} order PCB for my projects.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
    \item User need to define the layer of the pcb (single / double).
    \item User need to choos if he want green masking in his PCB.
    \item User need to define the dimension of the PCB
    \item User need to upload his PCB schematic in PDF format
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
    \item Schematic malfunctioning
    \item PCB is not rectangular sized.
    \end{itemize}
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
 
    
\subsection{Shopping Cart}    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
     \textbf{As a user,}\\ \textbf{I want to} keep product in a shopping cart \textbf{so that} I can buy them in a package.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
    \item In the product detail page, user press add to cart button to store it to cart.
    \item User can modify product quantity in the cart.
    \item User can store multiple product simultaneously in the cart.
    \item User can confirm order or remove an item from cart.
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
    \item Product not available.
    \item Cart reach maximum 5 item.
    \end{itemize}
 
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%   
 
 
\subsection{Search product / Category}    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
     \textbf{As a user,}\\ \textbf{I want to} search product by name or category \textbf{so that} I can find them easily.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
    \item In the product catalogue, user need to insert product name, or select which category of product user need.
    \item a list of product that match this criteria will be visible for browsing.
    \item User can view product detail by clicking them.
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
    \item Product not available.
    \item Wrong keyword inserted.
    \item Database error.
    \end{itemize}
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
 
\subsection{Wish list}    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
     \textbf{As a user,}\\ \textbf{I want to} save the product in the wish list \textbf{so that} I can get them next time.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
    \item In the product detail page user can click wish-list button and store it for future browsing.
    \item User can view the product in his wish-list next time.
    \item User can add product to cart from wish-list.
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
    \item Product out of stock.
    \item Database error.
    \end{itemize}
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    
    
\subsection{Item availablity remainder}    
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
     \textbf{As a user,}\\ \textbf{I want to} get notified when quantity of a product in my wish-list less than 5 \textbf{so that} I can buy it before it run out of stock.
    
    
    \textbf{Confirmation / Acceptance}
    \begin{itemize}
    \item When a product quantity is less than 5, It will notify the customer who save it to their wish list.
    \item User can by check the notification in the notification-bar.
    \item User can buy it then.
    \end{itemize}
    
    
    \textbf{Failure Criteria}
    \begin{itemize}
    \item Any other user buy all the product available at once. It can not send notification then.
    \item User remove the product from his wish-list.
    \end{itemize}
 %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    


\section{Non Functional Requirements}

\subsection{Performance Requirments}
\begin{itemize}
    \item System must not accumulate with large number of users.
    \item Response to any kind of interaction must take no longer than 5 seconds to appear on the screen.
\end{itemize}

\subsection{Security Requirments}

\begin{itemize}
    \item System will use secure database
    \item Normal users can just read or write information but they can not edit or modify existing information.
    \item Admin have full access to the system
\end{itemize}

\subsection{Safety Requirements}
\begin{itemize}
    \item System use must not cause any harm to human users.
\end{itemize}








