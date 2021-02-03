```js
{
  entities: {
    friends: {
      1: {
        id: 1,
        userId: 1,
        friendId: 2,
      },
      2: {
        id: 2,
        userId: 1,
        friendId: 3,
      },
    },
    users: {
      1: {
        id: 1,
        username: "Ginger Spice",       
      },
      2: {
        id: 2,
        username: "Baby Spice",       
      },
      3: {
        id: 3,
        username: "Scary Spice",       
      },
    },
    posts: {
      1: {
        id: 1,
        posterId: 2,
        body: "2021 reunion tour!",
      },
    },
    comments: {
      1: {
        id: 1,
        commenterId: 3,
        postId: 1,
        body: "plus, we're making SpiceWorld II!!!"
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    
  },
  session: { currentUserId: 1 }
}
```