```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "nate@squat.com",
        fname: "nate",
        lname: "oh",
        birthday: 01/01/2000,
        bio: "I like to squat!",
        city: "San Francisco",
        school: "Squat University",
        profilePicUrl: "assets/profilepics/nate1.jpg",
        coverPicUrl: "assets/coverpics/nate1.jpg"
      },
      2: {
        id: 2,
        email: "alex@squat.com",
        fname: "alex",
        lname: "yudit",
        birthday: 02/01/2000,
        bio: "I like to eat!",
        city: "San Francisco",
        school: "Snack University",
        profilePicUrl: "assets/profilepics/alex1.jpg",
        coverPicUrl: "assets/coverpics/alex1.jpg"
      },
      3: {
        id: 3,
        email: "ken@squat.com",
        fname: "ken",
        lname: "ashe",
        birthday: 03/01/2000,
        bio: "I like to do burpees!",
        city: "San Francisco",
        school: "Burpee University",
        profilePicUrl: "assets/profilepics/ken1.jpg",
        coverPicUrl: "assets/coverpics/ken1.jpg"
      }
    },
    posts: {
      11: {
        id: 11,
        body: "Do you like to squat?",
        picUrl: "assets/coverpics/squat3.jpg",
        profileUserId: 2,
        postAuthorId: 1,
        postPicUrl: "assets/coverpics/squat2.jpg"
      },
      15: {
        id: 15,
        body: "I just did 1,000 burpees!",
        profileUserId: 3,
        postAuthorId: 3
      }
    },
    comments: {
      26: {
        id: 26,
        body: "I hate squatting! I like eating!",
        postId: 11,
        commentAuthorId: 2
      },
      29: {
        id: 29,
        body: "Squatting is good for you!",
        postId: 11,
        commentAuthorId: 1
      }
    },
    likes: {
      43: {
        id: 43,
        authorId: 3,
        likeableType: "post",
        likeableId: 11
      },
      48: {
        id: 48,
        authorId: 1,
        likeableType: "comment",
        likeableId: 26
      }
    },
    friendships: {
      54: {
        id: 54,
        user1Id: 2,
        user2Id: 3
      },
      55: {
        id: 55,
        user1Id: 3,
        user2Id: 2
      }
    },
    friendRequests: {
      31: {
        id: 31,
        requesterId: 3,
        requesteeId: 1
      },
      33: {
        id: 33,
        requesterId: 2,
        requesteeId: 1
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    postForm: ["Post body cannot be blank"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```