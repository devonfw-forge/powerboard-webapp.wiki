# POWERBOARD
## Dashboard
The dashboard is a visual display of all data of a team. The purpose of a dashboard is to provide information regarding the KPI's at a glance.
Dashboard shows 5 KPI's, Team Status and sprint details of the team.

### Team Status
	It shows the condition / progress of the project. 
	There are 3 values -
		* On track: Project is progressing or developing as planned, scheduled, or expected
		* Off track: Project is unlikely to be successful or correct.
		* Potential Risk: It is an uncertain stage that may or may not go as planned.
	Team Status is calculated based on client satisfaction, burndown and velocity.

### Sprint Details
	A sprint is a short, time-boxed period when a scrum team works to complete a set amount of work.
	Below attributes are shown in sprint -
		* Sprint: Sprint indicates the Current Sprint Number / ID.
		* Sprint Day: Represents the current day of the sprint.
		* Sprint Duration: Denotes the duration / time-period of a sprint.
	Sprint details of team is collected from [JIRA](https://e-3d-jira2.capgemini.com/).

### Team Spirit 
	It shows the rating from 1 to 10 of a team's fellowship, support and team work. 
	Team Spirit rating is taken from Team Spirit Application which has the responsibility to gather the team spirit rating of the team.
	According to the rating, 3 emoji's will appear -
		* Sad: Represented for low rating and filled with red color.
		* Neutral: Represented for medium rating and filled with yellow.
		* Happy: Represented for high rating and filled with green.
		
### Client Satisfaction
	It shows the rating from 1 to 10 that determines how happy the clients are with the project. 
	This rating is derived from OTACE which collects the client satisfaction rating.
	According to the rating, emoji's will appear similar to team spirit.

### Code quality
	Code quality is a metric that can be used to classify code as good or bad. 
	Code Quality has been taken from [SonarQube](https://www.sonarqube.org/) (An open-source platform developed by Sonar Source for continuous inspection of code quality. 
	Sonar does static code analysis, which provides a detailed report of bugs, code smells, vulnerabilities, code duplications).
	In Code quality, it shows 4 quantities which are -
		* Bugs: Number of bug (A coding mistake that can lead to an error or unexpected behavior at runtime) issues.
		* Code Smells: Total count of Code Smell (A maintainability issue that makes your code confusing and difficult to maintain) issues.
		* Code Coverage: It is the percentage of code which is covered / validated under test procedure. 
		* Quality Gate: State of the Quality Gate associated to your Project. Possible values are : ERROR, OK. 

### Burndown
	It is an information about both the work they have completed on a project and the work that is yet to be done within a given time period.
	Burndown details are taken from sprint details of a team from JIRA.
	Details showed in burndown are mentioned below -
		* burndown: It reports where we stand on the implementation of work within a given time period.
			  Possible value are -
				* Ahead Time: Work done is more than expected.
				* Behind Time: Work done is less than expected.
				* On Time: Work done is equal to expected.
		* Remaining Duration: It shows the remaining duration along with unit of the sprint.
		* Remaining Work: It shows the remaining work of the sprint.
		* Updated Date: It shows the last updated date of the sprint.

### Velocity
	Velocity is a simple calculation measuring units of work completed in a given timeframe.
	Velocity taken from sprint details of a team from JIRA.
	Details showed in velocity are mentioned below -
		* Average Velocity: It is an average of all previous sprints. It is calculated from all sprints of a team.
		* Committed: It shows total committed work of sprint.
		* Completed: It shows total work completed until now of current sprint.
		* Updated Date: It shows the last updated date of the sprint.
		
	
	
	
