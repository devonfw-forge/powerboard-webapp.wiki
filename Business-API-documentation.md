## Business API documentation

## C4 architecture
The hierarchy of these diagrams allows us to understand the software architecture at the level of detail we need.<br/>

Below is the context diagram describing the Powerboard system and the other software systems it interacts with.



<img width="658" alt="Context2" src="https://user-images.githubusercontent.com/74342449/174727349-f062e0a0-1cf7-435b-9f6a-a5f64684e6e5.PNG">


***
Below is the container diagram that zooms into the powerboard system and shows different containers that make up this system.<br/>


<img width="649" alt="Container3" src="https://user-images.githubusercontent.com/74342449/174729182-6f4e2aa5-2988-482a-89ec-24eca1aaaf5c.PNG">



## Business API Structure

We have used Nest(7.5.1) in Node(14.14.6) to build our Business API.
Business API is structured by creating following modules other than app module.<br/>


### Ad Center
This module involves all operations regarding AD Center Repository.
### Core
This module has two sub modules.<br/>
    1. **Auth**: 
        It is responsible to Authenticate the user.<br/>
    2. **User**: 
        It is responsible for all the operations related to User.
### Dashboard
This module is responsible for Sprint Details and 5 KPI's (Team Spirit, Client Satisfaction, Code Quality, Burndown and Velocity).
### Email
This module responsible to send email notifications to users using simple email service.
### File Storage
This Module is responsible to add and delete files in cloud.
### Multimedia
This module is responsible to do operations regarding files on database and cloud.
### Shared
This module consists of commonly used exceptions, filters, interfaces, loggers and models.
### Team Links
This module is responsible for all operations regarding links of a team.
### Teams
This module is responsible for add, remove, view and edit teams.
### Visibility
This module is responsible for authorization of a user.

***
**General Structure of Module**<br/>
Each module follows below structure except shared module.
* Controller
* Model
    1. DTO
    2. Entities
* Services


