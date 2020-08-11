## Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `Header`
    * Components
    * `Footer`

Render the following routes between `Header` and `Footer`:
* `/`
  * `MainPage`
* `/users/signup`
  * `SignupForm`
* `/users/login`
  * `LoginForm`
* `/carrier_posts/create`
  * `CarrierPostForm`
* `/carrier_posts/edit`
  * `CarrierPostForm`
* `/carrier_posts/:carrierPostId`
  * `CarrierPostShow`
* `/carrier_posts`
  * `CarrierPostIndex`
    * `CarrierPostIndexItem`