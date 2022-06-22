## Powerboard web app documentation<br/>
Powerboard web app technical documentation

We have used angular 11 to build our powerboard web application

The web application is structured by creating following modules
There are four main modules other than app module in the structure:

## Auth module
Auth module is responsible authentication and reset password process for a user.<br/>
It consists of following components
* Auth component
* Reset password component
	
## Teams module
Teams module involves various features of a team.<br/>
It consists of following components:
* Dashboard component
* Link component
* Multimedia component
* Project display component
* Slideshow component

## Config Module
Config modules is responsible for configuration of team, user.<br/>
It consists of following components:
* Config component 
* Setup component
* Team component

## Shared Module

 Shared Module consists of a set of commonly used pieces such as pipes, general services and model into one module and export them to any module
 that imports the Shared Module. 


Each module is further divided into following three folder:
* components
* model
* services 


## Service URL
We have defined the service base URL in "UrlPaths.ts" file