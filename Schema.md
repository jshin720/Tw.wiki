## `Users`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `username`        | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | bigInt    | not null, indexed     |

 * index on `username`, unique: true
 * index on `session_token`, unique: true


## `Shopping_cart`

| column name    |  data type  |        details        |
|----------------|-------------|:---------------------:|
| `id`           |   integer   | not null, primary key |
| `quantity`     |   integer   |        not null       |
| `user_id`      |   integer   | not null, foreign key |
| `furniture_id` |   integer   | not null, foreign key |
| `created_at`   |   datetime  |        not null       |
| `updated_at`   |   datetime  |        not null       |

 * index on `user_id`, unique: true
 * index on `product_id`, unique: true
 * `user_id` foreign key referencing user table primary key
 * `product_id` foreign key referencing products table primary key


## `Furniture`

| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `furniture_name`  | string    | not null              |
| `furniture_type`  | integer   | not null              |
| `furniture_color` | string    | not null              |
| `cart_id`         | integer   | foreign key, indexed  |
| `review_id`       | integer   | foreign key, indexed  |

 * index on `cart_id`, unique: true
 * index on `review_id`, unique: true
 * `cart_id` foreign key referencing carts table primary key
 * `review_id` foreign key referencing reviews table primary key

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `body`        | text      | not null              |
| `stars`       | integer   | not null              |
| `reviewer_id` | integer   | foreign key, indexed  |
| `product_id`  | integer   | foreign key, indexed  |

 * index on `stars`, unique: true
 * index on `reviewer_id`, unique: true
 * index on `product_id`, unique: true
 * `reviewer_id` foreign key referencing reviews table primary key
 * `product_id` foreign key referencing products table primary key


# Bonus
***
## `Wish_list`

| column name    | data type |        details        |
|----------------|-----------|:---------------------:|
| `id`           | integer   | not null, primary key |
| `quantity`     | integer   |        not null       |
| `user_id`      | integer   | not null, foreign key |
| `furniture_id` | integer   | not null, foreign key |
| `created_at`   | datetime  |        not null       |
| `updated_at`   | datetime  |        not null       |

 * index on `user_id`, unique: true
 * index on `product_id`, unique: true
 * `user_id` foreign key referencing user table primary key
 * `product_id` foreign key referencing products table primary key
