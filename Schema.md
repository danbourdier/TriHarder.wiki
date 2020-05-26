# Schema

### `users`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `username`  | string  | not null, unique  |
| `email`  |  string | not null, unique  |
| `password_digest`  | string  |  not null |
| `session_token`  | string  | not null, unique  |
| `created_at`  | date_time  | not null  |


### `event`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `name of Event`  | string  | not null, unique  |
| `date Scheduled`  |  date_time | not null |
| `location`  | string  |  not null, minimum length |
| `number of Participants` | integer | not null |
| `host_Name` | string  | not null, unique  |
| `host_Email` | string  | not null |
| `host_cell_number` | string | not null |
| `description` | text  | not null |
| `created_at`  | date_time  | not null |
| `host_id` | integer | not null, indexed, foreign_key |
| `participant_id` 1 | integer | indexed, foreign_key, unique|
| `participant_id` 2 | integer | indexed, foreign_key, unique|
| `participant_id` 3 | integer | indexed, foreign_key, unique|
| `participant_id` 4 | integer | indexed, foreign_key, unique|
| `participant_id` 5 | integer | indexed, foreign_key, unique|

* All `participant_id` are indexed
* All `participant_id`, `host_id`, reference `users`