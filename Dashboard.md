
## Dashboard

The dashboard is a visual display of Key Performance Indicators for a team. Below are the 5 KPI's displayed on the dashboard.

### Team spirit 

<img width="399" alt="TeamSpirit" src="https://user-images.githubusercontent.com/74342449/173515860-5448f601-9bbd-4241-8423-3bbc006003d5.PNG">

***

It shows the rating from 1 to 10 of a team's fellowship, support and team work. Team Spirit rating is taken from Team Spirit Application which has the responsibility to gather the team spirit rating of the team.

According to the rating, emoji will appear -
* Sad: Represented for low rating and filled with red color.
* Neutral: Represented for medium rating and filled with yellow.
* Happy: Represented for high rating and filled with green.
		
### Client satisfaction
<img width="394" alt="ClientSatisfaction" src="https://user-images.githubusercontent.com/74342449/173516172-a849db22-66d9-4f62-b464-863378eb6c39.PNG">

***


It shows the rating from 1 to 10 that determines how happy the clients are with the project.
This rating is derived from OTACE which collects the client satisfaction rating.
According to the rating, emoji's will appear similar to team spirit.

### Code quality
<img width="793" alt="CodeQuality" src="https://user-images.githubusercontent.com/74342449/173516114-b9c74f0c-74ae-4246-9030-d2cb99c81761.PNG">

***


Code quality is a metric that can be used to classify code as good or bad. 
Code suality has been taken from [SonarQube](https://www.sonarqube.org/) (An open-source platform developed by Sonar Source for continuous inspection of code quality. 
Sonar does static code analysis, which provides a detailed report of bugs, code smells, vulnerabilities, code duplications).
In Code quality, it shows 4 quantities which are -
* Bugs: Number of bug (A coding mistake that can lead to an error or unexpected behavior at runtime) issues.
* Code smells: Total count of Code Smell (A maintainability issue that makes your code confusing and difficult to maintain) issues.
* Code coverage: It is the percentage of code which is covered / validated under test procedure. 
* Quality gate: State of the Quality Gate associated to your Project. Possible values are : ERROR, OK. 

### Burndown
<img width="791" alt="Burndown" src="https://user-images.githubusercontent.com/74342449/173516069-03d0bdc0-8fda-4148-8091-e50430825528.PNG">

***


It is an information about both the work they have completed on a project and the work that is yet to be done within a given time period.
Burndown details are taken from sprint details of a team from [JIRA](https://e-3d-jira2.capgemini.com/).
Details showed in burndown are mentioned below -

* burndown: It reports where we stand on the implementation of work within a given time period.
  Possible value are -
   * Ahead time: Work done is more than expected.
   * Behind time: Work done is less than expected.
   * On time: Work done is equal to expected.
* Remaining duration: It shows the remaining duration along with unit of the sprint.
* Remaining work: It shows the remaining work of the sprint.
* Updated date: It shows the last updated date of the sprint.

### Velocity

<img width="788" alt="Velocity" src="https://user-images.githubusercontent.com/74342449/173515980-7d2e956a-b991-4f09-be15-2554e56bac1f.PNG">

***

Velocity is a simple calculation measuring units of work completed in a given timeframe.
Velocity taken from sprint details of a team from [JIRA](https://e-3d-jira2.capgemini.com/).

Details showed in velocity are mentioned below -
* Average velocity: It is an average of all previous sprints. It is calculated from all sprints of a team.
* Committed: It shows total committed work of sprint.
* Completed: It shows total work completed until now of current sprint.
* Updated date: It shows the last updated date of the sprint.


When you create a new team with no data then the dashboard of the new team will be as shown below

<img width="599" alt="Dashboard" src="https://user-images.githubusercontent.com/91549681/185949396-fa381218-1795-451d-99d3-6ca8fbfb9554.png">

		
	
	
	
