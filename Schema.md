## `Users`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | string    | not null              |
| password_digest | string    | not null              |
| session_token   | bigInt    | not null, indexed     |

 * index on username, unique: true
 * index on session_token, unique: true


## Shopping_cart

| column name  | data type |        details        |
|--------------|:---------:|:---------------------:|
| id           |  integer  | not null, primary key |
| quantity     | integer   | not null              |
| product_name | string    | not null              |
| product_type | string    | not null              |
| user_id      |  integer  | not null, foreign key |
| product_id   |  integer  | not null, foreign key |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

 * index on user_id, unique: true
 * index on product_id, unique: true
 * 
 * user_id foreign key referencing user table primary key
 * product_id foreign key referencing products table primary key


## Furniture

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| furniture_name | string    | not null              |
| type           | integer   | not null              |
| fill           | string    | not null              |
| color          | string    | not null              |
| price          | integer   | not null              |
| cart_id        | integer   | foreign key, indexed  |
| review_id      | integer   | foreign key, indexed  |

 * index on cart_id, unique: true
 * index on review_id, unique: true
 * cart_id foreign key referencing carts table primary key
 * review_id foreign key referencing reviews table primary key

## reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| body        | text      | not null              |
| stars       | integer   | not null              |
| reviewer_id | integer   | foreign key, indexed  |
| product_id  | integer   | foreign key, indexed  |

 * index on stars, unique: true
 * index on reviewer_id, unique: true
 * index on product_id, unique: true
 * reviewer_id foreign key referencing reviews table primary key
 * product_id foreign key referencing products table primary key