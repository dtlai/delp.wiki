# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users` - returns user information for writers of reviews on business page
* `GET /api/users/:id` - returns user information for specified user
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out


## `businesses`
* `GET /api/businesses` - returns relevant businesses
* `GET /api/businesses/:id` - returns profile page for specified business

## `reviews`
* `GET /api/reviews` - returns reviews for specified business
* `GET /api/reviews/:id` - returns specified review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - updates/edits a specified review 
* `DELETE /api/reviews/:id` - removes a specified review 
