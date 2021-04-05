``` javascript

{

  entities: {
    users: {
      1: {
        id: 1,
        username: "iamtheone12",
        first_last_name: "Gerald Bloom",
        email: "Gerald_Bloom@yahoo.com",
        location: "San Francisco"

      },
       2: {
        id: 2,
        username: "jonlow334",
        first_last_name: "Jonathan Herald",
        email: "jlow1203@yahoo.com",
        location: "Las Vegas"
      },
    
    business: {
      13: {
        id: 13,
        name: "Applebees",
        category_id: 2,
        reviewIds: [13],
        category: "American",
        street: "333 Bell st",
        city: "San Francisco",
        zip_code: "94030",
        webpage: "applebees.com",
        phone_number: (650)-333-1448,
        price: "10",
        rating: 2,
     
      },
      49: {
        id: 49,
        name: "Ginto",
        category_id: 4,
        reviewIds: [49],
        category: "Japanese",
        street: "3443 Montgomery st",
        city: "Portland",
        zip_code: "94032",
        webpage: "gintoexpresso.com",
        phone_number: (421)-322-1798,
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
        user_id: "11",
        business_id: "2",     
      },
     5: {
        id: 5,
        businessId: 5,
        rating: 2.3,
        body: "Delicious meal",
        author_id: "32",
        business_id: "4",     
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