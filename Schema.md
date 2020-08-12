# MongoDB Schema

## `users` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| handle        | string   | not null, unique          |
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
| carrierId     | number   | not null, indexed         |
| origin        | string   | not null                  |
| destination   | string   | not null                  |
| travelDate    | date     | not null                  |
| transportation| string   | not null                  |
| fee           | number   | not null                  |
| parcelContents| string   | not null                  |
| maxWeight     | number   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on `carrierId`
* `carrierId` refers to `users`

## `shipper_posts` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| shipperId     | number   | not null, indexed         |
| origin        | string   | not null                  |
| destination   | string   | not null                  |
| parcelContents| string   | not null                  |
| maxWeight     | number   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* index on `shipperId`
* `shipperId` refers to `users`

## `bookings` 
| column name   | data type| details                   |
| ------------- |:--------:| -------------------------:|
| id            | number   | not null, primary key     |
| shipperId     | number   | not null                  |
| carrierId     | number   | not null                  |
| carrierPostId | number   | not null                  |
| parcelContents| string   | not null                  |
| createdAt     | datetime | not null                  |
| updatedAt     | datetime | not null                  |
* `shipperId` & `carrierId` refers to `users`