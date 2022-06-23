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

