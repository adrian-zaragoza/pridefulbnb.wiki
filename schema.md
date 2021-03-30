# users
| **column name**    | **data type** | **details**               |
|--------------------|---------------|---------------------------|
| `id`               | integer       | not null, primary key     |
| `email`            | string        | not null, indexed, unique |
| `password_digest`  | string        | not null                  |
| `session_token`    | string        | not null, indexed, unique |
| `first_name`       | string        | not null                  |
| `last_name`        | string        | not null                  |
| `birth_date`       | date          | not null                  |
| `current_location` | string        | not null                  |
| `phone_number`     | integer       | not null                  |
| `gender`           | string        | not null                  |
| `identity`         | string        | not null                  |