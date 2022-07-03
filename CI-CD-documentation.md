## CI/CD documentation
<br/>
CI/CD can be pictured as a pipeline, where new code is submitted on one end, tested over a series of stages (source, build, test, staging, and production), and then published as production-ready code.<br/>
<br/>
Once logged in the user is now on the AWS management console.<br/>

Search for "Code Pipeline"<br/>
<br/>
A pipeline is a workflow construct that describes how software changes go through a release process.<br/>
Each pipeline is made up of a series of stages. The AWS CodePipeline is a fully managed, continuous delivery service that helps automate release pipelines for fast and reliable application and infrastructure updates

There are 3 pipelines:

* test-api : Powerboard business API pipeline<b/>
* data-aggregator-service-first : Powerboard data aggregation service pipeline<br/>
* test1-webapp : Powerboard web app pipeline<br/>


**test1-webapp**<br/>
In the webapp there are 3 stages as described below:<br/>

**Source** <br/>
<img width="826" alt="MicrosoftTeams-image (41)" src="https://user-images.githubusercontent.com/74342449/175864400-bd359865-7cb8-4748-84a4-bea98eeedb9f.png">

<br/>

* In this stage an action is defined and action provider is selected here as GitHub version 2.<br/>
* A connection is established with GitHub.<br/>
* Next choose repository in GitHub account and then choose a branch<br/>
* Output artifact (any files to be built) from the previous step is ingested as an input artifact to the Build stage.
* Choose a name for the output artifacts

<br/>

**Build** <br/>
* AWS CodeBuild is a fully managed build service in the cloud. <br/>
* CodeBuild compiles your source code, runs unit tests, and produces artifacts that are ready to deploy.<br/>
* A buildspec is a collection of build commands and related settings, in YAML format, that CodeBuild uses to run a build.
* Include a buildspec as part of the source code define a buildspec when you create a build project.
* Define build spec inside CodeBuild -> Build projects -> test-webapp-build as shown below

<img width="551" alt="webappbuildspec" src="https://user-images.githubusercontent.com/74342449/175862997-a0f47021-4901-41d0-b618-4512ad739237.PNG">


<br/>

<br/>

**Deploy**<br/>
* Deployment stage contain a deployment action that deploys code to a compute service.
* In Deploy provider, choose Amazon S3.
* For Static website hosting we use S3 bucket
* In the S3 permissions tab, the bucket policy is written in JSON. Include the following permissions:
    * access to the objects stored in the bucket<br/>
    * allow CORS: defines a way for client web applications that are loaded in one domain to interact with resources in a different domain

* Since the bucket is configured as a static web site, the website link is available at Bucket website endpoint in the properties tab of the S3 bucket.<br/>


<br/>

### test-api
<br/>
It consists of 2 stages as described below:

**Source**<br/>
<br/>
<img width="827" alt="MicrosoftTeams-image (39)" src="https://user-images.githubusercontent.com/74342449/175863462-43bea756-a2ac-4e30-9651-bde2a280201e.png">

<br/>

* In this stage an action is defined and action provider is selected here as GitHub version 2.<br/>
* A connection is established with GitHub.<br/>
* Next choose repository in GitHub account and then choose a branch<br/>
* Output artifact (any files to be built) from the previous step is ingested as an input artifact to the Build stage.

**Build**<br/>
<br/>
<img width="820" alt="MicrosoftTeams-image (40)" src="https://user-images.githubusercontent.com/74342449/175863707-075bfda7-071f-4c22-b6cf-11ba8da1c908.png">
<br/>
* Select the action provider as code build.<br/>
* Select input artifact as source artifact. <br/>
* Select build type as single build.<br/>
* Choose a name for output artifacts.<br/>

**Deploy**
<br/>
* To prepare your application to run on Amazon ECS, you create a task definition. <br/>
* **Task Definition**<br/>
    * A task definition is required to run Docker containers in Amazon ECS.
    * It can be thought of as a blueprint for your application. 
    * A task definition is a set of instructions that tells Amazon ECS how to run Docker containers. Task definitions are written in JSON or manually 
      configured through the AWS Management Console.
* **Cluster**<br/>
    * Cluster is a logical grouping of tasks or services.<br/>
    * Your tasks and services are run on infrastructure that is registered to a cluster. 
    * Create a cluster named **test-api-cluster**<br/>



<img width="540" alt="configure-service-ecs" src="https://user-images.githubusercontent.com/74342643/175868649-53007761-859f-4489-92e1-8c51889e1155.png">
<br/>
<br/>
 
* Used fargate as the launch type. Fargate is a better option for high performance. <br/>
* **Task** : This is a running container with the settings defined in the Task Definition. It can be thought of as an “instance” of a Task Definition. <br/>
* **Service** : Defines long running tasks of the same Task Definition. This can be 1 running container or multiple running containers all using the same Task Definition.<br/>

For credentials and account related information contact :[przemyslaw.majtyka@capgemini.com](przemyslaw.majtyka@capgemini.com)











