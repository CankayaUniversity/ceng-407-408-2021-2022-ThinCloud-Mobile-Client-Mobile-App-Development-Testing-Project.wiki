# 1.INTRODUCTION
## 1.1. Purpose
This document aims to shed light on the architectural design created and explain the expected/desired graphics of each interface. It includes the Thincloud Mobile Application step requirements.

## 1.2 Scope
The scope of this document aims to shed light on the architectural design required for the Mobile Application Step of the ThinCloud System to work and to explain the expected/desired graphics of each interface.

## 1.3 Glossary
* Client: The client takes part on the client side in information transfers provided by the server or host. If it is explained with an example scenario, when the client  tries to log in to a website, it reaches the main web server and requests information from this server.
* Interface: Interface is the borderline software and/or hardware unit that allows two systems to interact with each other or a user with a system.
* SDD: A software design document is a representation of a software design that is to be used for recording design information, addressing various design concerns, and communicating that information to the design’s stakeholders. 
* Server: Servers actually; These are digital systems where software, programs are installed and run, allowing multiple users to share data. Servers, which are much stronger than a normal computer, are configured to manage multiple tasks simultaneously and faster.


## 1.4 Overview 
### 1.4.1 Overview of Document
This document is organized to show the system design, architectural design, decomposition description, user interfaces and the requirements matrix in the given order and describe each of them explicitly. In addition, the components of the software and hardware environments, the relations of the components with the classes.and what requirements are needed for them to work together, architectural views,collaboration, state and activity diagrams of architectural requirements are included.This document describes the created interface for “Thincloud Computing Client Project Mobile Application Stage”.
### 1.4.2 Overview of Project
This Project centralizes the computer systems (Desktop, Mobile, Laptop) that may exist in an organization in a single cloud-based center; It aims to enable organizations to access the entire information architecture via a remote data center with only a network client board (ThinCloud) without purchasing a computer and server system, and to manage all their operations over this system.
For this project there are many needed interfaces which all belonging designs are included in this document. The system aims to provide the visitor with the option to register and provide basic information about the project about the login interface. The interface will change depending on whether the user is registered or not.
There will also be an interface related to pricing and sessions options. Apart from these, there will also be an interface where we can see the hardware features of the computer we are currently using and increase or decrease these features.

## 1.5 Motivation 
We are a group of senior students working in the field of mobile applications in the computer engineering department. As a group, a mobile application works with 'Thin Client' and 'Client Zero' cloud systems. 
This project is both the only platform and project of our country in this field, as well as the only project in the field of virtualization infrastructures (Hypervisors). Our aim is to develop this project.
ThinCloud Informatics Project, centralization of computer systems (Desktop, Mobile, Laptop, etc.) that may exist in an organization in a single cloud-based center; It aims to enable organizations to access all information architecture and manage all their transactions over a remote data center with only a network client card (ThinCloud) without purchasing a computer and server system.
In this project, we aim to develop the mobile application so that it can be easily accessed by more audiences.
This document details the Mobile Application Phase of the ThinCloud Cloud Computing Client Project.

# 2. ARCHITECTURE DESIGN

## 2.1. Architecture Design Approach
ThinCloud Cloud Computing Client Project is an internet-based system that provides computing resources for computers and other devices that can be used at any time and shared among users.The architecture of the project was designed with the aim of establishing and developing a system that brings users together with maximum capacity and performance.The functionality of the system is carried out by focusing on user interfaces and communication between client and server. The user interfaces are designed with simplicity, user experiences, effectiveness and intelligibility in mind. It is also important to understand user satisfaction for performance tracking. In the following sections, the designs are explained in detail.

### 2.1.1 Class Diagram

![](https://user-images.githubusercontent.com/93543994/147831392-10817d7f-1733-48d5-8e0f-2798cdc74238.png)


## 2.2. Architecture Design of Application 

### 2.2.1. User Management 

-------------------------------------------------------------------------

2.2.1.1 Landing Page:

![1](https://user-images.githubusercontent.com/93543994/147831017-f5ee7aca-d2e3-49f3-997b-5e49861f7640.jpg)



Summary: This is the page that appears on the screen when the application is opened.
Actor: All users
Trigger: None
Precondition: Opening the application
Basic Sequence:The name of the application is displayed on the screen regardless of who opens the application.
Exception: Internet connection may not be available.

Post Condition: Member and all admins will be redirected to the Create Profile page if they are logging in for the first time.
Priority: High
Assumptions: Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.2 Main Page:

![2](https://user-images.githubusercontent.com/93543994/147831018-38c98da5-d76a-43c5-bb7d-db9e3c1bc703.jpg)


Summary: Users and admins can log in to the application.
Actor: Users & admins
Trigger: Login button, Create an account button and Loging Using Social Media Buttons
Precondition: All users and admins must be logged into the application and have an internet connection.
Basic Sequence:
1. Member and all admins should open the application.
2. Users and admins can login or register.

Exception: Member and all admins can enter the wrong e-mail and password combination or wrong e-mail format.
Post Condition: None.
Priority: Low
Assumptions:  Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.3 Register Page
 
![3](https://user-images.githubusercontent.com/93543994/147831020-83d65c6b-b2a5-4e35-901c-a32706547b1e.jpg)

Summary: User can login, register, update personal information and exit the system.
Actor: User and Administrator
Trigger: Record button
Precondition: The user must run the application.
Basic Sequence:
1. If the user does not have an account, they must be registered.
2. The user enters the user name and password into the system.
3. User can change update button from user.
Exception: The e-mail address may have already been taken or the password does not meet the standards.
4. The administrator can delete a user account by selecting the delete button from the administrator menu.
5. The administrator can approve a newly registered user account by selecting confirm from the administrator menu.
6. The administrator can add a new administrator by selecting the add new administrator button from the administrator menu.
7. The user can exit the system by selecting the exit button.
Exception: Database connection failed.
Post Condition: None
Priority: Low

-------------------------------------------------------------------------

2.2.1.4  Login Page

![4](https://user-images.githubusercontent.com/93543994/147831022-300b197b-b90b-41f9-bdc1-8666f86def11.jpg)


Summary: Members and admins can log in to the application.
Actor: Users & admins
Trigger: Login button
Precondition: Member and all admins must register before trying to log in into the application.
Basic Sequence:
Member and all admins shall open the application.
 If the member and all admins did not log in before, the opening page will be the Login page.
Member and all admins shall log in to the application by entering their e-mail and password.
After the login operation, the member and all admins will be directed to the Create a Profile page if they are logging in for the first time. Further logins will direct them to the Feed page.
Exception: Member and all admins can enter the wrong e-mail and password combination or wrong e-mail format.
Post Condition: Member and all admins will be redirected to the Create a Profile page if they are logging in for the first time. Further logins will direct them to the Feed page.
Priority: High
Assumptions: Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.5 My Computer Page

![5](https://user-images.githubusercontent.com/93543994/147831023-87caca9f-1636-4bb9-97a4-5247e6e54114.jpg)


Summary: Users select a computer with the features they need through the application and allow them to connect to the computer with the features they choose.(The user can change the properties of the selected computer system)
Actor:  All users
Trigger:  My computer,My payment,connect computer,Upgrade,Add New Computer,Digital Art,Motion&Video,Engineering,Other
Precondition: 
1. The user sees the features of the computer to be designed on the My Computer screen.
2. Selects the computer to be designed according to the Performance and RAM Storage features.(The user can change the previously selected features from the Upgrade button)
3. In the Connection section, it checks that the connection is successful.
4. By pressing the Connect Computer button, it sends a request to connect to the computer.
Exception: It may not click on Digital Art, Motion&Video, Engineering, Other buttons.
Priority: High
Assumptions: Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.6 Add New Computer Page  

![6](https://user-images.githubusercontent.com/93543994/147831025-1bbe62be-9fd7-478c-88c6-f210556f5d84.jpg)


Summary: Users select a computer with the features they need through the application, see the features they choose and pay.
Actor:  All users
Trigger: Add New Computer,payment buttons,Continue to payment
Precondition:
1. The user sees the properties of the computer to be designed on the My Computer screen.
2. The user must pay to purchase the system, which is formed according to the features he chooses. 
Exception: System features
Post Condition: Realization of payment
Priority: High
Assumptions: Member and all admins must be connected to the internet.



-------------------------------------------------------------------------

2.2.1.7 My Payments Page
 
![7](https://user-images.githubusercontent.com/93543994/147831026-e75185e5-a2cd-48a0-a2c6-bc6c87cf0456.jpg)

Summary: Users who make the payment check the system features and membership periods through the application.Users can cancel their membership or extend their membership period if they wish.
Actor:  All users
Trigger: My Payments,Connect computer,Upgrade
Precondition: 
1. The user sees the properties of the computer to be designed on the My Payment screen.
2. The user can control the membership periods through the system.
3. The user can cancel their membership or extend the membership period if they wish.
Post Condition: None
Priority: High
Assumptions:  Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.8 Sidebar 

![8](https://user-images.githubusercontent.com/93543994/147831027-1dc6bb56-0e69-435d-b367-7e2a3b083c6e.jpg)


Summary: It is the side menu where the settings, communication and exit buttons are located.
Actor: Users & Admins
Trigger: Settings, Communication and Exit Buttons
Precondition: Users and admins must be logged in and click the sidebar button in the upper right corner.
Basic Sequence:
1. User and admin click the sidebar button to open the sidebar menu.
2. Three buttons are encountered. These buttons are settings, communication and exit buttons.
3. The user who wants to log in to the settings page or the admin settings button, the user who wants to enter the contact page or the admin contact button, the user who wants to log out should click the logout button.
Exception: Sidebar menu button may not be clicked.
Post Condition: None.
Priority: High
Assumptions: Member and all admins must be connected to the internet.

-------------------------------------------------------------------------

2.2.1.9 Settings Page

![9](https://user-images.githubusercontent.com/93543994/147831028-3bb3a942-f2a0-4880-b31f-ad0b1dfedaf5.jpg)

Summary: This is the page that offers the opportunity to change the user name, e-mail, password, date of birth and registration information entered for social media accounts.
Actor: Users&Admins
Trigger: Gmail and Facebook buttons
Precondition:Users and admins must be logged in and click the sidebar button in the upper right corner. After that, it should open the settings page by clicking the settings button.
Basic Sequence:
1. To edit the user name, the person's user name must be clicked.
2. To edit e-mail, click on the e-mail section of the person.
3. To edit the password, the person's password must be clicked on.
4. To arrange a birthday, the person's birthday must be clicked on.
5. Facebook or gmail buttons can be clicked for social media links.
Exception: Sidebar menu button may not be clicked.
Post Condition: None
Priority: Medium
Assumptions: None


***

## 2.3 Activity Diagram

FOTO

***

# 5. REQUIREMENTS MATRIX

![](https://user-images.githubusercontent.com/93543994/147831338-f74d833d-4d2f-424d-b3dd-fe098f5e9bf0.JPG)


# 6. REFERENCES
https://towardsdatascience.com/10-common-software-architectural-patterns-in-a-nutshell-a0b47a1e9013
https://link.springer.com/content/pdf/10.1007/s13347-014-0153-z.pdf

