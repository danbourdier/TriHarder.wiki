# Schema

### `users`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `f_name`  | string  | not null, indexed, unique  |
| `l_name`  | string  | not null, indexed, unique  |
| `gender`  | string  |  |
| `birth_date`  | date_time  | not null|
| `email`  |  string | not null, unique  |
| `location` | string | not null |
| `password_digest`  | string  |  not null |
| `session_token`  | string  | not null, indexed, unique  |
| `created_at`  | date_time  | not null  |
|`updated_at`|date_time|not null|

* index on `session_token, unique: true`
* index on `username, unique: true`


### `workouts`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `name_of_workout`  | string  | not null, unique  |
| `time_of_event` | date_time | not null|
| `activity` | string | not null |
| `distance` | float | not null |
| `description` | text | not null |
| `start_point`  | string  |  not null, minimum length |
| `end_point`  | string  |  not null, minimum length |
| `user_id` | integer  | not null, unique, indexed, foreign_key |
| `created_at`  | date_time  | not null |
| `updated_at`  | date_time  | not null |

* index on `name_of_workout, unique: true`
* index on `user_id, unique: true`
* index on `user_name, unique: true`
* `user_id`, references `users`

### `gears`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `brand`  |  string |  not null |
| `model`  |  integer |  not null |
| `name`  |  string |  not null |
| `mileage`  |  float |  not null |
| `user_id`  |  integer |  not null, indexed, foreign_key |
| `retired`  |  boolean |  inclusion: {true, false} |

* index on `user_id`
* `user_id` references `users`


### `stats`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `total_distance` | float | not null |
| `total_duration` | float | not null |
| `total_workouts` | integer | not null |
| `total_calories` | float | not null |
| `weight` | float | not null |
| `user_id` | integer | not null, indexed, foreign_key |
| `workout_id` | integer | not null, indexed, foreign_key |

* index on `user_id`
* `user_id` references `users`
* `workout_id` references `workouts`
* index on `workout_id`

### `status`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `user_id` | integer | not null, indexed, foreign_key |
| `body` | text | not null, minimum length |
| `created_at` | date_time | not null |
| `updated_at` | date_time | not null |

* `user_id` references `users`
* index on `user_id`

### `friends`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `friend_id` | integer | not null, indexed, foreign_key |
| `status_id` | integer | not null, indexed, foreign_key |
| `created_at` | date_time | not null |
| `updated_at` | date_time | not null |

* `friend_id` references `users`
* index on `friend_id`
* `status_id` references `status`
* index on `status_id`

### `likes`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `liker_id` | integer | not null, indexed, foreign_key |
| `likee_id` | integer | not null, indexed, foreign_key |
| `comment_id` | integer | not null, indexed, foreign_key |
| `created_at` | date_time | not null |
| `updated_at` | date_time | not null |

* `liker_id` references `users`
* index on `liker_id`
* `likee_id` references `users`
* index on `likee_id`
* `comment_id` references `comments`
* index on `comment_id`

### `comments`
| Column name  | Data_type  |  Constraint |
|---|---|---|
| `id`  |  integer |  not null, primary key |
| `author_id` | integer | not null, indexed, foreign_key |
| `liker_id` | integer | not null, indexed, foreign_key |
| `body` | text | not null |
| `created_at` | date_time | not null |
| `updated_at` | date_time | not null |

* `liker_id` references `users`
* index on `liker_id`
* `author_id` references `users`
* index on `author_id`