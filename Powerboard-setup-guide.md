## Powerboard setup guide
 
Devonfw-IDE is a tool to automate setup and update of development environment.<br/>

## Building application on local<br/>
To build application on local execute below commands:


**1.** To setup the devonfw-IDE visit the download and install sections of this [page](https://github.com/devonfw/ide/blob/master/documentation/setup.asciidoc)<br/>

  Once IDE setup is done. Clone Powerboard application in workspace:
* To clone the Powerboard web app visit [Powerboard Web app](https://github.com/devonfw-forge/powerboard-webapp/tree/develop-0.0.1)

 git clone -b develop-0.0.1 https://github.com/devonfw-forge/powerboard-webapp.git


* To clone Powerboard business API visit [Poweboard business API](https://github.com/devonfw-forge/powerboard-business-api/tree/develop-0.0.1)<br/>

  git clone -b develop-0.0.1 https://github.com/devonfw-forge/powerboard-business-api.git


* To clone Powerboard data aggregation service visit [Data aggregation service](https://github.com/devonfw-forge/powerboard-data-aggregation-service/tree/develop-0.0.1)<br/>

  git clone -b develop-0.0.1 https://github.com/devonfw-forge/powerboard-data-aggregation-service.git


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

* To run test cases execute the below command<br/>
 **yarn test:dev**

**4.** Build data aggregation service<br/>

* Go to the My-Projects folder(created at install step) and open vscode-main.bat as shown below

<img width="509" alt="Openvscode" src="https://user-images.githubusercontent.com/74342449/175250636-dc0c25bf-6020-4c7b-92b1-29a279cc3307.PNG">

***
* Go to file and open the data aggregation cloned project into the vs code
* Create **.env** file inside the src folder
* Add DB configuration in the .env file
    The following details should be present in the .env file<br/>
         TYPEORM_USERNAME = postgres<br/>
         TYPEORM_PASSWORD = your password here<br/>
         TYPEORM_DATABASE = database name<br/>
         TYPEORM_PORT = 5432

* Execute the following commands to install all modules and build the application<br/>
        **npm install**<br/>
        **yarn build**<br/>
* To run the nest application execute the below command<br/>
        **yarn start:dev**

* To run test cases execute the below command<br/>
 **yarn test:dev**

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
* To run test cases execute the below command<br/>
  **ng test**<br/>
* Localhost:4200 is default port where angular application starts in case the port is changed, change it in respective property as well.<br/>


* To check sonar reports follow the following steps:
   * Install [SonarQube](https://www.sonarqube.org/downloads/)
   * Extract sonarQube zip file in a folder
   * Get into sonarqube -> bin -> windows-x86 -> click on StartSonar.bat<br/>
     once sonar is up you can see the below screen<br/>
  
<img width="659" alt="SsonarUP" src="https://user-images.githubusercontent.com/74342449/175503721-62286b4c-fe8e-4730-9c5a-3402126dd1e2.PNG">

***

   * Create a new file at the root level named "sonar-project.properties.ts"<br/>
   * Add the following properties to the file:<br/>
       sonar.host.url=http://localhost:9000<br/>
       sonar.login= enter username<br/>
       sonar.password= enter password<br/>
       sonar.projectKey=test-app<br/>
       sonar.projectName=test-app<br/>
       sonar.projectVersion=1.0<br/>
       sonar.sourceEncoding=UTF-8<br/>
       sonar.sources=src<br/>
       sonar.exclusions=**/node_modules/**<br/>
       sonar.exclusions=**/src/config/model/**<br/>
       sonar.tests=src<br/>
       sonar.test.inclusions=**/*.spec.ts<br/>
       sonar.typescript.lcov.reportPaths=coverage/lcov.info<br/>

* Execute the below command to run sonar
  *  **npm install sonar-scanner --save-dev**<br/>
  *  **npm run sonar**<br/>
we see the below terminal once the above command runs successfully<br/>

<img width="722" alt="sonarRun" src="https://user-images.githubusercontent.com/74342449/175510290-4210219c-5ce8-415d-b598-160fa7f9a9ea.PNG">









