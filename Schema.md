# Schema

### `users`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `username`  | string  | not null, indexed, unique  |
| `email`  |  string | not null, unique  |
| `cell_number` | string | not null, unique |
| `location` | string | not null |
| `password_digest`  | string  |  not null |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | date_time  | not null  |

* index on `session_token, unique: true`
* index on `username, unique: true`

### `event`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `name_of_event`  | string  | not null, unique  |
| `time_of_event` | date_time | not null, unique |
| `date_scheduled`  |  date_time | not null |
| `address`  | string  |  not null, minimum length |
| `number_of_participants` | integer | not null |
| `host_name` | string  | not null, unique, indexed, foreign_key  |
| `host_email` | string  | not null, indexed, foreign_key |
| `host_cell_number` | string | not null, indexed, foreign_key |
| `description` | text  | not null, minimum length |
| `created_at`  | date_time  | not null |
| `host_id` | integer | not null, indexed, foreign_key |
| `participant_id` 1 | integer | indexed, foreign_key, unique|
| `participant_id` 2 | integer | indexed, foreign_key, unique|
| `participant_id` 3 | integer | indexed, foreign_key, unique|
| `participant_id` 4 | integer | indexed, foreign_key, unique|
| `participant_id` 5 | integer | indexed, foreign_key, unique|

* index on all `participant_id, unique: true` 
* index on `host_id, unique: true`
* index on `host_name, unique: true`
* index on `host_email, unique: true`
* index on `host_cell_number, unique: true`
* All `participant_id`, references `users`
* `host_id`, `host_name`, `host_email`, `host_cell_number` references `users`
