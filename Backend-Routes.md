## HTML 
* `GET / StaticPagesController#root`

## API Endpoints 
 ### `users`
* `GET /api/users` - displays user information 
* `POST /api/users` - user signup 

### `session`
* `POST /api/session` - user log in
* `DELETE /api/session` - user log out
### `businesses`
* `GET /api/businesses` - returns business 
* `GET/api/businesses/:id` - returns business info page 
* `GET/api/businesses/:reviewId` - returns reviews of business 
### `reviews`
* `GET /api/reviews` - returns reviews
* `GET /api/reviews/:id` - returns specific review 
* `GET /api/reviews/:businessId` - returns specific business 
* `POST /api/reviews` - creates review
* `PATCH /api/reviews/:id` - edit a review 
* `DELETE /api/reviews/:id` - destroys the review





