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



