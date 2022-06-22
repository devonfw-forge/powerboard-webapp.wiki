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
Business API is structured by creating following modules other than app module.
Each module follows below structure except shared module.
* Controller
* Model
> DTO
> Entities
* Services

### Ad Center


