```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "small frog",
        description: "a photo of a tiny frog",
        userId: 1,
      },
      2: {
        id: 2,
        title: "big frog",
        description: "a photo of a large frog",
        userId: 3,
      },
      3: {
        id: 3,
        title: "medium frog",
        description: "a photo of a regular sized frog",
        userId: 25,
      }
    },
    user: {
      1: {
        id: 1,
        username: "frog_lover",       
      },
      30: {
        id: 30,
        username: "steph_curry",
      }
    },
    tags: {
      3: {
        id: 3,
        name: "frog",
      }
    },
    tagged_photos: {
      4: {
        id: 4,
        tag_id: 3,
        photo_id: 3,
      }
    },
    albums: {
      3: {
        title: "Puppies",
        id: 3,
        description: "A collection of puppy photos",
        user_id: 1,
      }
    },
    photosAlbums: {
      5: {
        id: 5,
        photoId: 4,
        albumId: 10,
      }
    },
    comments: {
      10: {
        id: 10,
        photoId: 3,
        userId: 1,
        body: "That frog is dope!"
      }
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    (pending other errors to include),
  },
  session: { currentUserId: 1 }
}
```