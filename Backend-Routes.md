# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out


## `businesses`
* `GET /api/businesses` - returns relevant businesses
* `GET /api/businesses/:id` - returns profile page for specified business

## `reviews`
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - updates/edits a specified review 
* `DELETE /api/reviews/:id` - removes a specified review 
