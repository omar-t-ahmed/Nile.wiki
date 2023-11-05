js```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "johnsmith@email.com",
        // Other user properties
      },
      2: {
        id: 2,
        email: "rayblue@example.com",
      }
    },
    items: {
      1: {
        id: 1,
        name: "Apple AirPods Pro (2nd Generation)",
        price: 199.99,
        category: "Electronics"
      },
      2: {
        id: 2,
        name: "Mens Black Tee (long sleeve)",
        price: 10.99,
        category: "Clothing"
      }
    },
    carts: {
      1: {
        id: 1,
        userId: 1
      }, 
      2: {
        id: 2,
        userId: 2
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "This is a great product!",
        rating: 5,
        userId: 1
        itemId: 1
      },
      2: {
        id: 1,
        body: "Cheap material",
        rating: 2,
        userId: 1
        itemId: 2
      }
    },
  },
  ui: {
    loading: true/false
    modal: true/false
  },
  errors: {
    login: ['invalid username or password']
    registration: ['password must be at least 8 characters']
    cart: ['exceeded item limit']
  },
  session: {
    currentUserId: 2
  },
}


```