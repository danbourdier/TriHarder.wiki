# Schema

### Users Table
| Column name  | Data_type  |  Constraint |
|---|---|---|
| Id  |  integer |  not null, primary key |
| Username  | string  | not null, unique  |
| Email  |  string | not null, unique  |
| Password_digest  | string  |  not null |
| Session_token  | string  | not null, unique  |
| Created_at  | date_time  | not null  |


### Event Table
| Column name  | Data_type  |  Constraint |
|---|---|---|
| Id  |  integer |  not null, primary key |
| Name of Event  | string  | not null, unique  |
| Date Scheduled  |  date_time | not null |
| Location  | string  |  not null, minimum length |
| Number of Participants | integer | not null |
| Host_Name  | string  | not null, unique  |
| Host_Email | string  | not null |
| Host_cell_number | string | not null |
| Description | text  | not null |
| Created_at  | date_time  | not null |
| Host_id | integer | not null, indexed, foreign_key |
| `Participant_id` 1 | integer | indexed, foreign_key, unique|
| `Participant_id` 2 | integer | indexed, foreign_key, unique|
| `Participant_id` 3 | integer | indexed, foreign_key, unique|
| `Participant_id` 4 | integer | indexed, foreign_key, unique|
| `Participant_id` 5 | integer | indexed, foreign_key, unique|

* All `Participant_id` are indexed