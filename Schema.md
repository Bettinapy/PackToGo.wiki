# MongoDB Schema
## `user_types` (user type??)
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| user_type     | string   | not null, indexed, unique |
* index on user_type, unique: true

## `users` (user type??)
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | integer  | not null, primary key     |
| handle        | string   | not null                  |
| email         | string   | not null, indexed, unique |
| user_type_id  | integer  | not null, indexed         |
| password_digest| string  | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* index on email, unique: true
* user_type_id refers to `user_types`
