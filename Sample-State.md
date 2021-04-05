``` javascript

{

  entities: {
    users: {
      1: {
        id: 1,
        username: "iamtheone12",
        firstName: "Gerald",
        lastName: "Bloom,
        email: "Gerald_Bloom@yahoo.com",
        location: "San Francisco"

      },
       2: {
        id: 2,
        username: "jonlow334",
        firstName: "Jonathan",
        lastName: "Herald',
        email: "jlow1203@yahoo.com",
        location: "Las Vegas"
      },
    
    business: {
      13: {
        id: 13,
        name: "Applebees",
        categoryId: [2],
        reviewIds: [13],
        street: "333 Bell st",
        city: "San Francisco",
        zipcode: "94030",
        webpage: "applebees.com",
        phoneNumber: (650)-333-1448,
        price: "10",
        rating: 2,
     
      },
      49: {
        id: 49,
        name: "Ginto",
        category_id: [4],
        reviewIds: [49],
        street: "3443 Montgomery st",
        city: "Portland",
        zipcode: "94032",
        webpage: "gintoexpresso.com",
        phoneNumber: (421)-322-1798,
        price: "34",
        rating: 5,  
      }
    },
    category: {
       1:{
        id: 1,
        category: "Japanese",
       },
      
       2: {
        id: 2,
        category: "American"
       }
    },
    review: {
      7: {
        id: 7,
        businessId: 7,
        rating: 5,
        body: "the food was gross",
        userId: "11",
        businessId: "2",     
      },
     5: {
        id: 5,
        businessId: 5,
        rating: 2.3,
        body: "Delicious meal",
        authorId: "32",
        businessId: "4",     
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    reviewForm: ["body cannot be blank"],
  },
  session: { currentUserId: 13 }
}
```