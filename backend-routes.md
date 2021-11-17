# Backend Routes

## `Html`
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

### `shopping_cart`
***
* `GET /api/carts/:id` - returns a shopping_cart
* `POST /api/carts` - create a shopping_cart
* `PATCH /api/carts` - updates a shopping_cart - it will add or remove items
* `DELETE /api/carts` - deletes the shopping_cart

### `furniture`
***
* `GET /api/furniture` - returns all 
* `GET /api/furniture/:id` - returns a specific furniture
* `GET /api/furniture/type` - return furniture by type

### `reviews`
***
* `POST /api/reviews` - creates a review
* `GET /api/reviews` - returns reviews  


