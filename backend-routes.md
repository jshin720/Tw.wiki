# Backend Routes

## `HTML`
***
*  `GET / StaticPagesControllers#root`

## API Endpoints
***

### `users`
***
*  `GET /api/users/:id` - return user information and shopping_cart items
*  `POST /api/user` - sign up

### `session`
***
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `orders`
***
* `GET /api/orders/` - returns all order
* `GET /api/orders/:id` - returns specific order
* `POST /api/orders` - create an orders 
* `PATCH /api/orders/:id` - updates an specific order - quantity
* `DELETE /api/orders/:id` - deletes an specific order 

### `furniture`
***
* `GET /api/furniture` - returns all 
* `GET /api/furniture/:id` - returns a specific furniture
* `GET /api/furniture/type` - return furniture by type

### `reviews`
***
* `GET /api/reviews` - returns reviews
* `GET /api/furniture/:id/reviews` - returns all reviews for a specific furniture
* `POST /api/furniture/:id/reviews` - creates a review for a specific furniture
* `DELETE /api/furniture/:id/reviews/:id` - creates a review for a specific furniture


