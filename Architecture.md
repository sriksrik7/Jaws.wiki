# Overview

Our solution will allow users to subscribe to alerts of their choosing through a standard web-based application. The front-end, email subscription component of our application will lean heavily on out-of-the-box, SaaS-level solutions; namely WordPress and a popular email subscription WordPress plugin that has yet to be specifically selected. Our solution will send updates to the subscribed users through the use of a backend Python service that handles the ingestion of shark data, as well as the scheduling and generation of alert emails. This service will leverage an external API (most likely the Gmail API) to handle the submission out of outbound emails.

# Technology Stack

## Backend
* Python (core backend service)
* Python Requests (rest client for API integration)
* Gmail API (submission of outbound emails)
## Front End
### Proof of Concept
* Google Forms
### First Tier Solution
* WordPress (website)
* MailPoet Email WordPress Plugin		
### Second Tier Solution
* iOS Native Mobile Application   
## Hosting
* Google Cloud Platform

# Solution Design

## System Context view
![](https://github.com/sriksrik7/Jaws/blob/main/images/Level1_System_Context.png)
## Level 2 - Container view
![](https://github.com/sriksrik7/Jaws/blob/main/images/Level2_Container.png)
## Level 3 - Container view
![](https://github.com/sriksrik7/Jaws/blob/main/images/Level3_Container.png)
## Level 4 - Code view
![](https://github.com/sriksrik7/Jaws/blob/main/images/Level4_Code.png)

# Non-functional requirements
## Performance Requirements
1. The system shall allow 100 simultaneous users.
2. The system shall store 100,000 user information.
3. 95% of the update shall be processed in less than 1 sec.
4. The system should be able to keep a database for all user data.
5. The system should be easy to use/user-friendly.
6. The system data should be displayed in a clear and neat way.
7. The website shall be capable to handle 100000 users without affecting the performance of the system.
 
## Logical database requirements
1. The system shall store user information in the system for the last five years.
2. The system allows the individual user to see his data any time after login.
3. The size of the software shall not exceed 10 MB.
4. The system shall have at least 1GB of a hard drive.
 
## Standards compliance
1. The system shall display the shark information graphically.
2. The system shall follow safety standards defined by the health management system.
3. The system shall use end-to-end encryption.
4. The system application shall use PEP 8 style guide for python code.

## Software system attributes

### Reliability
1. The system shall not fail No more than 5 experimental runs out of 1000.

### Availability
1. The system shall available 99% of the time.

### Security
1. The system shall lock a user’s account after four consecutive unsuccessful log-in attempts within a period of five minutes.
2. The user should be notified via email about the security breach.

### Portability
1. The system shall be portable with various web browsers.

## Organizing the specific requirements
1. Users of the system shall identify themselves using their user ID and password.


# Assumptions

A few assumptions that we have about this project are as follows: 
* we will be gaining access to the shark database based on which we will be making our predictions on sharks' movement. 
* To manage such huge data we hope that we are able to have a free cloud hosting service since this is a nonprofit application. 
* The users' demands do not exceed our “Free tier” of cloud service.
* In case of no real database access, use fake data generation.