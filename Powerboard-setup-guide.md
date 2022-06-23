## Powerboard setup guide
 
Devonfw-IDE is a tool to automate setup and update of development environment.<br/>

## Building application on local<br/>
To build application on local execute below commands:


**1.** To setup the devonfw-IDE visit the download and install sections of this [page](https://github.com/devonfw/ide/blob/master/documentation/setup.asciidoc)<br/>

  Once IDE setup is done. Clone Powerboard application in workspace:
* To clone the Powerboard web app visit [Powerboard Web app](https://github.com/devonfw-forge/powerboard-webapp/tree/develop-0.0.1)

<img width="469" alt="FrontEndClone" src="https://user-images.githubusercontent.com/74342449/175265224-388a785c-0296-41b1-ac66-919d0f1f8362.PNG"><br/>


***

* To clone Powerboard business API visit [Poweboard business API](https://github.com/devonfw-forge/powerboard-business-api/tree/develop-0.0.1)<br/>
<img width="502" alt="cloneBusinessAPI" src="https://user-images.githubusercontent.com/74342449/175246682-c34371ac-b971-418e-bb78-76adbb13eccf.PNG">

***

* To clone Powerboard data aggregation service visit [Data aggregation service](https://github.com/devonfw-forge/powerboard-data-aggregation-service/tree/develop-0.0.1)<br/>

<img width="564" alt="cloneAggregationService" src="https://user-images.githubusercontent.com/74342449/175247358-08db69bb-5aa2-47c0-86f9-cae6707ed4b3.PNG"><br/>

***
**2.** Database setup<br/>

To setup the database we need to perform the following steps:<br/>
  * Install [PostgreSQL](https://www.postgresql.org/)<br/>
  * Search for PgAdmin and open it, on opening we see the below screen<br/>

<img width="752" alt="PGAdmin" src="https://user-images.githubusercontent.com/74342449/175282407-48a0e79f-039d-4897-9706-ea6e0aebbe5d.PNG"><br/>
<br/>

***

  * Expand the left menu servers -> PostgreSQL13 -> Databases
  * Right click on databases -> create -> Database as shown below<br/>

<img width="857" alt="CreateDb" src="https://user-images.githubusercontent.com/74342449/175283502-01848a6a-d5ca-4ec4-9dd0-d1339344d125.PNG">
<br/>

***
  * Create database by entering database name and click on save

<img width="474" alt="CreateDBName" src="https://user-images.githubusercontent.com/74342449/175284401-75e9de34-02de-4d84-bff0-e349e05e124f.PNG"><br/>

***


**3.** Build Powerboard backend
 * Go to the My-Projects folder(created at install step) and open vscode-main.bat as shown below

<img width="509" alt="Openvscode" src="https://user-images.githubusercontent.com/74342449/175250636-dc0c25bf-6020-4c7b-92b1-29a279cc3307.PNG">

***
* Go to file and open the backend cloned project into the vs code
* Create **.env** file inside the src folder
* Add DB configuration in the .env file
    The following details should be present in the .env file<br/>
          DB_PASSWORD= "enter your DB password"<br/>
          DB_HOST="localhost"<br/>
          DB_DATABASE="enter your database name"<br/>
          DB_PORT=5432<br/>
          DB_USERNAME="postgres"<br/>

* Execute the following commands to install all modules and build the application<br/>
        **npm install**<br/>
        **yarn build**<br/>
* To run the nest application execute the below command<br/>
        **yarn start:dev**
    
After executing the above steps we se the below screen<br/>


<img width="730" alt="Applicationstarted" src="https://user-images.githubusercontent.com/74342449/175269675-316105bf-d075-45ad-abfd-3e95b6cf80b8.PNG">

***

**4.** Build data aggregation service<br/>

* Go to the My-Projects folder(created at install step) and open vscode-main.bat as shown below

<img width="509" alt="Openvscode" src="https://user-images.githubusercontent.com/74342449/175250636-dc0c25bf-6020-4c7b-92b1-29a279cc3307.PNG">

***
* Go to file and open the data aggregation cloned project into the vs code
* Create **.env** file inside the src folder
* Add DB configuration in the .env file
    The following details should be present in the .env file<br/>
          DB_PASSWORD= "enter your DB password"<br/>
          DB_HOST="localhost"<br/>
          DB_DATABASE="enter your database name"<br/>
          DB_PORT=5432<br/>
          DB_USERNAME="postgres"<br/>

* Execute the following commands to install all modules and build the application<br/>
        **npm install**<br/>
        **yarn build**<br/>
* To run the nest application execute the below command<br/>
        **yarn start:dev**


**5.** Build Powerboard frontend<br/>

* Go to the My-Projects folder(created at install step) and open vscode-main.bat as shown below

<img width="509" alt="Openvscode" src="https://user-images.githubusercontent.com/74342449/175250636-dc0c25bf-6020-4c7b-92b1-29a279cc3307.PNG">

***
* Go to file and open the Powerboard web-app cloned project into the vs code
* Execute the below commands to build and run the application<br/>
    * **npm install**
    * **ng serve**
* On successfully executing the above commands we see the below screen<br/>

<img width="638" alt="frontEndExecuted" src="https://user-images.githubusercontent.com/74342449/175275747-e0bddecb-98e6-4ee0-a52d-a776ce12340b.PNG">

***
* Localhost:4200 is default port where angular application starts in case the port is changed, change it in respective property as well.<br/>


   








