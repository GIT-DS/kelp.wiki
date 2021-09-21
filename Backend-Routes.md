## HTML
+ `GET /StaticPagesController#root`
## users
+ `GET /api/users/:id` - gets the current users information
+ `POST /api/users` - creates a new user(signup)
## reviews
+ `GET /api/businesses/:busId/reviews` - gets all reviews for specific business
+ `POST /api/businesses/:busId/reviews` - create a new review for specific business
## businesses
+ `GET /api/businesses` - gets all of the businesses
+ `GET /api/businesses/:busId` - gets info for specific business
## sessions
+ `POST /api/sessions` - create new Session (signin)
+ `DELETE /api/sessions` - delete session (signout)