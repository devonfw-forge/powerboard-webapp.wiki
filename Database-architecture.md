## Database architecture

PostgreSQL is a powerful, open source object-relational database.

Below is the Entity Relationship diagram for Powerboard.<br/>
<img width="784" alt="class_diagram" src="https://user-images.githubusercontent.com/74342643/175273869-bd2416bd-af0d-4614-93ce-d41e92a0c77b.png">

## Tables

### User

| Column Name | Type | Description |
| --- | --- | --- |
| `username` | string | stores name of a user |
| `password` | string | stores encrypted password |
| `email` | string | stores email of a user |

### AD Center

| Column Name | Type | Description |
| --- | --- | --- |
| `name` | string | stores name of a ADCenter |

### Team Status

| Column Name | Type | Description |
| --- | --- | --- |
| `status_name` | string | stores name of a status |
| `status_description` | string | stores description of a status |



### Team

| Column Name | Type | Description |
| --- | --- | --- |
| `name` | string | stores name of a team |
| `team_code` | string | stores unique team key |
| `project_key` | string | stores unique project identification key |
| `logo` | string | stores logo path of a team |
| `status_update` | string | it defines whether status is updated or needs to update |
| `ad_center_id` | string | stores id of AD Center |
| `team-status_id` | string | stores id of team status  |
| `is_team_configured` | string | it tells that team is configured or not |


### Privileges

| Column Name | Type | Description |
| --- | --- | --- |
| `privilege_name` | string | stores name of a privilege |
| `privilege_description` | string | stores description of a privilege |

### User Role

| Column Name | Type | Description |
| --- | --- | --- |
| `role_name` | string | stores name of a role |
| `role_description` | string | stores description of a role |

### User Role Privilege

| Column Name | Type | Description |
| --- | --- | --- |
| `role_id` | string | stores id of a user role |
| `privilege_id` | string | stores id of a user privilege |


### User Session

| Column Name | Type | Description |
| --- | --- | --- |
| `user_id` | string | stores id of user |
| `is_password_changed` | string | Boolean to define whether the user changed password or not |
| `last_checked_project` | string | stores id of last checked-in team with respect to user |



### User Team

| Column Name | Type | Description |
| --- | --- | --- |
| `user_id` | string | stores id of a user |
| `team_id` | string | stores id of a team |
| `user_role_id` | string | stores id of a user role |


### Team Spirit Median

| Column Name | Type | Description |
| --- | --- | --- |
| `survey_median` | string | ================================== |
| `start_date` | string | stores timestamp of start date of a team spirit survey |
| `end_date` | string | stores timestamp of end date of a team spirit survey |
| `survey_code` | string | stores unique identification of team spirit survey |
| `team_name` | string | stores name of a team |


### Links Category

| Column Name | Type | Description |
| --- | --- | --- |
| `title` | string | stores title of a link category |


### Team Links

| Column Name | Type | Description |
| --- | --- | --- |
| `link_name` | string | stores name of a link |
| `link` | string | stores url of a link |
| `link_title` | string | stores id of link category |
| `team_id` | string | stores id of a team |


### Code Quality Snapshot

| Column Name | Type | Description |
| --- | --- | --- |
| `bugs` | string | stores number of bugs |
| `code_smell` | string | stores value of total code smells |
| `code_coverage` | string | stores percentage of code tested |
| `status` | string | stores status of code quality |
| `snapshot_time` | string | stores timestamp of report created for code quality  |
| `team_id` | string | stores id of a team |


### Scheduler Config

| Column Name | Type | Description |
| --- | --- | --- |
| `name` | string | stores name of third party service |
| `url` | string | stores url path of third party service |
| `start_date` | string | stores timestamp of start time of third party service |
| `is_active` | string | Boolean to define this third party service is active or not |
| `aggregation_frequency` | string | stores value which indicates frequency of call  |
| `team_id` | string | stores id of a team |










