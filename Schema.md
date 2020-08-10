# MongoDB Schema
## `roles` ?
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| role          | string   | not null, indexed, unique |
* index on role, unique: true

## `users` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| handle        | string   | not null                  |
| email         | string   | not null, indexed, unique |
| roleId        | number   | not null, indexed         |
| passwordDigest| string   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on email, unique: true
* roleId refers to `role`
