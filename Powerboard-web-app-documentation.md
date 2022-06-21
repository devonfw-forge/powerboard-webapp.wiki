## Powerboard web app documentation<br/>
Powerboard web app technical documentation

We have used angular 11 to build our powerboard web application

The web application is structured by creating following modules
There are four main modules other than app module in the structure:

## Auth Module:
It consists of:
* auth component
* Reset password component
	
## Teams Module:
It consists of 
* Dashboard component
* link component
* multimedia component
* project display component
* slideshow component

## Config Module:
It consists of:
* config component 
* setup component
* team component

## Shared Module

 Shared Module consists of a set of commonly used pieces into one module and export them to any module
 that imports the Shared Module. 


Each module is further divided into following three folder:
	components
 	model
	services 


## Service URL
We have defined the service base URL in "UrlPaths.ts" file