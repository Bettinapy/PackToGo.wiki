# MongoDB Schema

## `users` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| handle        | string   | not null                  |
| email         | string   | not null, indexed, unique |
| role          | string   | not null                  |
| passwordDigest| string   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on `email`, unique: true
* role can be one of two strings: "shipper" or "carrier"

## `carrier_posts` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| carrier_id    | integer  | not null, indexed         |
| origin        | string   | not null                  |
| destination   | string   | not null                  |
| transportation| string   | not null                  |
| fee           | integer  | not null                  |
| max_weight    | integer  | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on `carrier_id`
* `carrier_id` refers to `users`