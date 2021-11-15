# Sample State


`{`
`    entities: {`
        `users: {`
             `1: {`
                  `id: 1,`
                  `username: sampleUser@gmail.com,`
                  `password_digest: ndfsoifion34490345,`
                  `session_token: fdhsoh30402340,`
                  `cart_id: 1,`
                  `review: [],`
                `}`
               `},`
        `carts: {`
             `1: {`
                  `id: 1,`
                  `user: 1,`
                  `product: [3,5,7,8,9,4]`
                `}`
               `},`
        `products: {`
             `1: {`
                 `id: 3,`
                 `product_name: Neva Sectional,`
                 `pieces: 4,`
                 `fill: feather-down`
                 `color: 'Moon-dust',`
                 `price: 4,099,`
                 `cart_id: [3],`
                 `review_id: []`
                 `}`
               `},`
        `reviews: {`
                 `id: 1,`
                 `title: "Amazing Sectional",`
                 `body: "The section looks perfect in my livingroom and it is really comfortable",`
                 `stars: 5,`
                 `reviewer_id: 1,`
                 `product_id: 3`
               `}`
    `session: {`
             `currentUser: 2`
             `},`
   
    `errors: {`
             `account_create: 'Required fields cannot be blank.',`
             `review_input: 'Review cannot be blank.'`
            `}`
           `}`
`}`