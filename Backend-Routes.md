# API Endpoints

## users
* POST /api/users/register - sign up
* POST /api/users/login - log in
* GET /api/users/:userId - returns user information  // _will we need this for later?_

## carrier_posts
* POST /api/carrier_posts - create a new carrier post
* GET /api/carrier_posts - fetch all carrier posts
* GET /api/carrier_posts/:id - fetch post by id
* PUT /api/carrier_posts/:id - update post
* DELETE /api/carrier_posts/:id - delete post
* GET /api/carrier_posts/user/:id - fetch posts by user id (optional)
* [reference](https://stackoverflow.com/questions/32957123/express-router-crud-api-cannot-delete)