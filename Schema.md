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


### Hostings Table
| Column name  | Data_type  |  Constraint |
|---|---|---|
| Id  |  integer |  not null, primary key |
| Name of Hosting  | string  | not null, unique  |
| Date Scheduled  |  date_time | not null |
| Location  | string  |  not null, minimum length |
| Host_Name  | string  | not null, unique  |
| Host_Email | string  | not null |
| Description | text  | not null |
| Created_at  | date_time  | not null  |

