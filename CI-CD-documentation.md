## CI/CD documentation
<br/>
CI/CD can be pictured as a pipeline, where new code is submitted on one end, tested over a series of stages (source, build, test, staging, and production), and then published as production-ready code.<br/>
<br/>
Once logged in the user is now on the AWS management console.<br/>

Search for "Code Pipeline"<br/>
<br/>
A pipeline is a workflow construct that describes how software changes go through a release process.<br/>
Each pipeline is made up of a series of stages.<br/>

There are 3 pipelines:

* test-api : Powerboard business API pipeline<b/>
* data-aggregator-service-first : Powerboard data aggregation service pipeline<br/>
* test1-webapp : Powerboard web app pipeline<br/>


**test1-webapp**
There are 3 stages:<br/>

**Source** <br/>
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
* You can include a buildspec as part of the source code or you can define a buildspec when you create a build project.
* Define build spec inside CodeBuild -> Build projects -> test-webapp-build 



