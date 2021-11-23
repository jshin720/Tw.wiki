# Sample State

```
{
   entities: {
        users: {
             1: {
                  id: 1,
                  username: sampleUser@gmail.com,
                  passwordDigest: ndfsoifion34490345,
                  sessionToken: fdhsoh30402340,
                  cartId: 1,
                  review: [],
                }
               },
        shopping_cart: {
             1: {
                  id: 1,
                  quantity: 2,
                  user_id: 1,
                  furniture_id: 4,
                  furniture_name: Neva,
                  furniture_description: 5 piece
                }
               },
        furniture: {
             1: {
                 id: 3,
                furnitureName: Neva Sectional,
                 furnitureType: 4,
                 furnitureColor: 'Moon-dust'
                 }
               },
        reviews: {
                 id: 1,
                 title: "Amazing Sectional",
                 body: "The section looks perfect in my livingroom and it is really comfortable",```
                 stars: 5,
                 reviewer_id: 1,
                 furniture_id: 3
               }

           }
  session: {
            currentUser: 2
           },
  ui:    {
           loading: true/false,
           modal: true/false
         }
  errors: {
           account_create: 'Required fields cannot be blank.',
           review_input: 'Review cannot be blank.'
        } 
   }
```