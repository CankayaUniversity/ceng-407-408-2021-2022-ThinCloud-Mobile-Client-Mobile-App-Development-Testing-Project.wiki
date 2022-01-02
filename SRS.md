# 1.	INTRODUCTION 
## 1.1	Purpose
The purpose of the Software Requirements Document is to determine the requirements of the outputs targeted by the ThinCloud Project, to understand and make sense of the requirements in the best way, and to determine the studies and strategies that will ensure that appropriate actions can be taken. these requirements.

Within the ThinCloud ecosystem, there are software that serve many different purposes. These are software that helps ecosystem users to individually provide the operations they need. In order to provide these software and the relationships between them in the best way, the software requirements must be determined and defined.
 
The mobile application step of the Thincloud system, the software running on the ThinCloud Client, the Cloud Over Management Platform Software that provides ThinCloud management, the ThinCloud Mobile Interface Software that allows the ThinClouds to be managed independently of the device, and the ThinCloud, which allows this process to be done on local computers and to serve the systems on independent or local servers Hypervisor systems include ThinCloud HV Software. These software are systems that allow users to run and manage computer architecture and processes directly from the cloud.For this reason, it is necessary to plan and determine the requirements for each software separately and take action according to these requirements.



## 1.2	Scope of Project 
The scope of this document is to explain the requirements the UI design and software requirements in my mobile app development step of the Thincloud project, to collect the necessary information in this sense, to compile this information and to determine the requirements.
Performance, clean coding, fast interaction and security factors lie behind the software requirements and the ThinCloud ecosystem to interact with the user in the most efficient way. Within these elements, software requirement analysis was defined and studies were carried out in this context.


## 1.3	Glossary
* Client: The client takes part on the client side in information transfers provided by the server or host. If it is explained with an example scenario, when the client  tries to log in to a website, it reaches the main web server and requests information from this server.
* Interface: Interface is the borderline software and/or hardware unit that allows two systems to interact with each other or a user with a system.
* SDD: A software design document is a representation of a software design that is to be used for recording design information, addressing various design concerns, and communicating that information to the design’s stakeholders. 
* Server: Servers actually; These are digital systems where software, programs are installed and run, allowing multiple users to share data. Servers, which are much stronger than a normal computer, are configured to manage multiple tasks simultaneously and faster.


## 1.4	References

Reference is made to “IEEE Std 830-1998: IEEE Recommended Practice for Software Requirements Specifications” for this document template.

## 1.5	Overview of Document 
This document is the requirements specification document in the mobile application stage of the “ThinCloud Cloud Computing Client” project. The document has been prepared in order to indicate what will be done in the system, as a reflection of the requirements determination discussions of the system and the software. The general structure of the document is divided into sections and explained below.

Part 1 – Introduction: The introduction of the system and the document is explained.

Part 2 – Overall Description: General factors affecting the software product and its requirements are defined under the headings of product overview, product functions, user features, constraints, assumptions and dependencies.

Part 3 – Requirements Specification: In this section, the features desired in the system to be developed are explained by dividing them into sections. Within the system are the capabilities of the system (requirements that are functional) and requirements that are not functional but must be met.




# 2.	OVERALL DESCRIPTION


## 2.1	Product Perspective 


### 2.1.1 Developement Methodology
It is planned to use the Waterfall software development model in the development process of this project. The Waterfall Model is the first Process Model introduced. It is also called the linear sequential lifecycle model. It is very simple to understand and use. In a waterfall model, each phase must be completed before the next phase can begin, and there is no overlap in phases. The waterfall model is the oldest software development lifecycle approach used for software development. The waterfall model shows the software development process in a linear sequential flow. This means that any stage in the development process will only begin when the previous stage is completed. In this waterfall model, the phases do not overlap. The main advantages of the Waterfall Model can be summarized as follows; Simple planning and control possibilities, a simple and understandable model, clear demarcation of stages. Considering these facts, the waterfall Model is the most suitable methodology for the project. Figure 1 shows the steps of the waterfall development model.


## 2.2 User Characteristic
### 2.2.1 Users
* ThinCloud users must have internet access and have any mobile device to use the application.
* ThinCloud users should be entry, intermediate, upper and professional level users who have mobile device usage skills and have received adequate training in this field, are familiar with mobile device usage and working principles, have sufficient level of mobile device settings and features.

### 2.2.2 Admin
* Admins must have internet access and have any mobile device to use the application.
* The admin must know how use a ThinCloud Mobile Application.


# 3.	Requirements Specification
## 3.1	External Interface Requirements 

During the development of the interface structures of ThinCloud software, staff experienced in UI / UX used performance, shareable and trackable UI / UX specialized programs in UI / UX design. As a result of the user interface studies carried out in an innovative and creative way through these programs, the screens where each software will interact with the user and the relationships between these screens have been prepared and created.

During the interface configurations of all software, the Use-Case situations of the users were planned, page transitions, screen reactions, warnings, graphics, interactivity, layout, ergonomics, convenience, color and material elements were evaluated separately and user-system interfaces were produced for this purpose.

The following specialized programs were used in the creation and monitoring of system interfaces;

*  Figma and Figma Related Package Softwares
* Adobe Photoshop and Graphics Oriented Graphics Software
*  Zeppelin and Zeppelin-Related Packaged Software
* MS Visual Studio and Visual Studio Code Software


## 3.2	Functional Requirements 
### 3.2.1 Use Case Diagram
![](https://user-images.githubusercontent.com/93543994/147830765-e9922db1-5af4-4d71-be1f-c557288e7d16.JPG) 


### 3.2.2 Use Cases
![](https://user-images.githubusercontent.com/93543994/147830565-2be6a8cd-ad74-4390-86cc-77f921541b0f.JPG)
![](https://user-images.githubusercontent.com/93543994/147830567-cb2e4668-004f-4895-a205-7328d5b44311.JPG)
![](https://user-images.githubusercontent.com/93543994/147830568-594108f7-ee96-4a9a-8092-d980c4a1c047.JPG)
![](https://user-images.githubusercontent.com/93543994/147830569-c20eb518-954a-4a2c-96bc-dbf680006b6a.JPG)
![](https://user-images.githubusercontent.com/93543994/147830570-13124f5b-705e-43e0-9a40-245f350b1256.JPG)
![](https://user-images.githubusercontent.com/93543994/147830571-0bf3e470-c7af-4e4b-ac79-5c3fcf77136a.JPG)
![](https://user-images.githubusercontent.com/93543994/147830572-68fcbfd0-1c77-458a-a4c7-6dc86ad5bf6a.JPG)
![](https://user-images.githubusercontent.com/93543994/147830574-637b4c7f-ccbc-4be6-a8a3-3101bee4e445.JPG)
![](https://user-images.githubusercontent.com/93543994/147830575-cfef4faf-6f37-46f9-9858-7ec2443b5eff.JPG)

## 3.3 Quality Features

Our quality features and understanding for the ThinCloud Ecosystem and Software are designed to provide the best service to the user of the system and devices. Quality characteristics are examined under the following headings.




		3.3.1 Reliability

The system is planned to be a reliable ecosystem and quality. With this purpose, it is aimed that the ThinCloud system should be reliable in terms of use, security, system software and compatibility.

System crash frequency and severity, mean time between two crashes (“MTTF: mean time to failure”), mean time to repair (“MTTR: mean time to repair”), error or defect rate (“bugs or defect rate”) ”), maximum error or defect rate (“maximum bugs or defect rate”) are defined.

		3.3.2 Availability

In order to improve the usability features of the ThinCloud system, studies were carried out together with effective compatibility and usability methods.
The percentage of software available for use (“% of time available=MTTF/(MTTF+MTTR)”) was calculated and the usage percentage was increased to 89% by subtracting it in this way.

		3.3.3 Security

ThinCloud system, software and ecosystem perform transactions by performing data and packet encryption with high-bit encryption algorithms. It is aimed to securely communicate outgoing and incoming data by using VPN and packet encryption systems, especially in the stages of exiting and entering the unsecured networks. The use of certain encryption and cryptographic techniques is expressed by keeping purpose-specific records (“logs”) or historical data, assigning certain functions to different modules/users, restricting communication between parts of the program, and checking data integrity for critical variables. Apart from these, the datacenter systems, where the entire ThinCloud ecosystem is hosted, and especially the ThinCloud virtual machines are hosted, the network is secured from the very beginning with the Unified-Thread-Management (UTM) devices that act as a high-performance firewall with Zero-Day protection feature. Thus, the data of the ThinCloud ecosystem users, the packets and data they send and receive to the network, each information retrieved from the network, the common file areas and storage unit systems in the data center, as well as all kinds of virtualized systems, switchers and virtual machines created, are operated with high encryption and security.


		3.3.4 Maintainability (“Maintainability”)

In order to ensure efficient and fast maintenance of software and hardware in the ThinCloud ecosystem, they must meet the following requirements;

*  They must be remotely accessible at subnet layers and non-sub-user interface systems.
*  It should be able to allocate its own bandwidth, memory and processing power in the areas of update, maintenance, development and data collection.
*  They must have a main mechanism by which maintenance processes can be managed and reported.
*  In order to measure the quality of maintenance processes, they should be detailed and opinions should be taken in interaction with the user.



		3.3.5 Portability

Although the ThinCloud ecosystem and software are successful in migration and portability, especially virtualization systems are low in portability due to the many associated technologies they contain.


		3.3.6 Usability

Easy use, efficient functions and performance of ThinCloud software and hardware are the most important usage scenarios. For this reason, the usage scenarios, user interfaces and systems should be planned and operated in order to maximize the “Usability” of the users. These can be generalized as follows;

*  ThinCloud Network Client Device with Easy to Use and Setup
*  ThinCloud Hypervisor with Easy-to-Use and Setup Features
*  ThinCloud Softwares with Easy Manageability Features
*  Easily Configurable, Expandable and Customizable Virtual Machines

