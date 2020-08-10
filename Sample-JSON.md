```ruby
{
  entities: {
      bookings: {
      1: {
            id: 1,
         origin: "New York",
    destination: "Boston",
      carrierId: 1,
      shipperId: 3,
            fee: 20,
 transportation: flight,
 package_weight: 4,
     start_date: 2020-05-11,
    arrive_date: 2020-05-11,
      },
 carrier_posts: {
       1: {
            id: 1,
    carrier_id: 1,
         origin: "New York",
    destination: "Boston",
            fee: 20,
 transportation: flight,
     max_weight: 6,
     start_date: 2020-05-11,
    arrive_date: 2020-05-11,
          }
    },
   shipper_posts: {
       1: {
             id: 1,
     shipper_id: 2,
         origin: "New York",
    destination: "Boston",
 package_weight: 4,
     start_date: 2020-05-11,
    arrive_date: 2020-05-11,
          }
    }
     users: {
      1: {
                  id: 1,
           user_name: "John",
               email: "John@gmail.com",
           user_type: Shipper,
          bookingIds: [1,4,5]
        }
      },
   },
     ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currenUserId: 1}
 } 

```