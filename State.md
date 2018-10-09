```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "seinfeld2000",
        email: "therealjerry@gmail.com",
        followerIds: [2,3,4]
      },
      2: {
        id: 2,
        username: "costanzathemanza",
        email: "curiousgeorge@gmail.com",
        followerIds: [1,2,3,4]
      }
    }
    pictures: {
      1: {
        id: 1,
        author_id: 2,
        followerIds: [2],
        url: "AWS here"
      }
    }
    follows : {
      1: {
        id: 1,
        follower_id: 2,
        followee_id: 1
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect login information"],
    signup: ["Choose new credentials."]
  },
  session: {
    currentUserId: 1
  }
}
```