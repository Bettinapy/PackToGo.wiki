# MongoDB Schema

## `users` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| handle        | string   | not null                  |
| email         | string   | not null, indexed, unique |
| role          | string   | not null, indexed         |
| passwordDigest| string   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on email, unique: true
* role can be one of two strings: "shipper" or "carrier"
