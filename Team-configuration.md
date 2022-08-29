## Team configuration

The system admin and team admin can configure the team details for a particular team.
The admin can navigate to team configuration by clicking on the "configuration" icon(setting icon).

The configuration menu consists of the following 5 options:

## Edit team
<img width="900" alt="TeamConfiguration" src="https://user-images.githubusercontent.com/74342449/173336442-1738b179-47ed-4816-ba6b-bcb43ab4bcce.PNG"><br/>
In this section team code, project key, team logo and team spirit team name can be configured.<br />

Below are the functionalities and response for edit team.

**Functionality 1 :** Update Team Details
1. If all the details of the team are unique and valid
    * save details of the team. <br/>

**Functionality 2 :** Update team spirit team name
1. if Team spirit team name found in Team Spirit application.
    * if team name already exists in database
        * update team name in database and restart cron job.
    * if team name doesn't exist in database
        * add team name in database and start cron job.
2. If Team Spirit team name not found in Team Spirit application.
    * send error response "Team name not found in Team Spirit application.


**Response:**
	
**Case 1:** Both team details and team spirit team name saved
* shows acknowledgment as "Team updated successfully"	<br/>

**case 2:** If team details not save and team spirit team name saved
* shows error as "Unable to update team" <br/>

**case 3:** if team details saved and team spirit team name not saved
* shows error message as "Team name not found in Team spirit application"<br/>

**case 4:** if both team details and team spirit team name not saved
* shows error message as "Unable to update team"



***

## View members

<img width="900" alt="ViewMembers" src="https://user-images.githubusercontent.com/74342449/173337377-078c8244-e64f-4224-8e1d-945f6657d3bb.PNG">

This section displays the list of all members of the particular team.
***

The admin can perform the following operation for a member of a team:


* **Add member**    

<img width="567" alt="addMember" src="https://user-images.githubusercontent.com/74342449/173539490-0580f3f0-c120-49f1-9822-2eb6775a2151.PNG">

Upon clicking on the "Add Member" button on the right top corner opens a popup screen, where the details of the member(Username, Email Id, role) are filled and member is added to the team.
***

* **Delete member**<br />
     The admin can delete a member from a team by clicking on the delete icon.

* **Update role**<br />
<img width="421" alt="updateRole" src="https://user-images.githubusercontent.com/74342449/173539770-7e317add-a5a1-4fd2-a655-99771e3cf3fc.PNG">

The admin can update the role of a member by clicking on the edit icon(pencil icon).Upon clicking on this edit icon, it opens a popup screen where the admin can choose the role from the dropdown.
***

## Links

<img width="900" alt="LinksConfig" src="https://user-images.githubusercontent.com/74342449/173337439-1dc23d12-c267-46df-935b-7aa74df15ffe.PNG"><br />
This section displays list of all links for a team<br />

***

The admin can perform the following operation to configure links for a team :

* **Add link**<br />
<img width="562" alt="addLinks" src="https://user-images.githubusercontent.com/74342449/173539850-77f0b565-300a-4598-bd09-a73ea7ffd5c0.PNG">

The admin can add a link by clicking on the add link button. Upon clicking this button opens a popup screen, where the detail of the links(Link name, Link type, Link URL) are filled and link is added for the team.
***

* **Delete link**<br />
  The admin can delete a link for a team by clicking on the delete icon.

## Multimedia

<img width="900" alt="MultimediaConfig" src="https://user-images.githubusercontent.com/74342449/173337558-7f4a51be-ebe2-4ff1-b406-062c3c782279.PNG">

In this section the admin can configure images and videos for a team.
***

The admin can perform the following operations:

* **New folder**<br />

<img width="377" alt="addFolder" src="https://user-images.githubusercontent.com/74342449/173539913-7fbaa706-6167-42e5-bfdc-c349e9de464a.PNG"><br />
On clicking the "New Folder" button opens a popup screen, where the admin can add a new folder to the multimedia.
***

* **Add file**<br />

<img width="494" alt="AddFile" src="https://user-images.githubusercontent.com/74342449/173542912-ba9fdd93-9c92-48da-ada0-d59158eff330.PNG"><br />
On clicking the "Add File" button opens a popup screen the admin can add a multimedia file(image or video) for a team.
***

* **Add to slideshow**<br />
The admin can add specific multimedia files to display in the slideshow. To do this the admin can select the desired folder or files by checking the checkbox and then click on the "Add To Slideshow" button as a result these selected files will be displayed in the slideshow.

## Data upload

<img width="900" alt="DataUpload" src="https://user-images.githubusercontent.com/74342449/173337618-da57dd2e-d71c-4640-875b-767d38b8867b.PNG">


The admin can upload data manually for JIRA, Sonar and Client satisfaction in the following way:

* **JIRA**<br />
<img width="584" alt="Uploadjira" src="https://user-images.githubusercontent.com/74342449/173539993-5c3b8e3d-2432-4fa5-a9c4-e377405f761c.PNG">

The JIRA data for a team can be uploaded manually by uploading an xlsx file with the required data for a particular sprint.
***


* **SONAR**<br />
<img width="571" alt="UploadSonar" src="https://user-images.githubusercontent.com/74342449/173540044-b9dd580d-97a0-412f-b18e-6410943d5a46.PNG">

The Sonar data for a team can be uploaded manually by uploading an JSON file with the required data for a particular sprint.
***


* **Client satisfaction**<br />

<img width="609" alt="ClientRating" src="https://user-images.githubusercontent.com/74342449/173540258-b77b92b9-442a-4aaa-a9a6-5c9b423eaaac.PNG">

The admin can give a client satisfaction rating by submitting a value between 1 - 10.
***

  

