# MongoDB Schema
## `roles` ?
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| role          | string   | not null, indexed, unique |
* index on user_type, unique: true

## `users` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| handle        | string   | not null                  |
| email         | string   | not null, indexed, unique |
| role._id     | number   | not null, indexed         |
| password_digest| string  | not null                  |
| created_at    | datetime | not null                  |
| updated_at    | datetime | not null                  |
* index on email, unique: true
* role_id refers to `role`
