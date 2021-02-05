```js
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "small frog",
        description: "a photo of a tiny frog",
        user_id: 1,
        album_id: 1,
      },
      2: {
        id: 2,
        title: "big frog",
        description: "a photo of a large frog",
        user_id: 3,
        album_id: 1
      },
      3: {
        id: 3,
        title: "medium frog",
        description: "a photo of a regular sized frog",
        user_id: 25,
        album_id: null,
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
    tagged_photos: {
      2: {
        id: 2,
        photo_id: 2,
        tag_id: 34,
      }
    },
    tags: {
      3: {
        id: 3,
        name: "frog",
      }
    },
    photos_album: {
      5: {
        id: 5,
        photo_id: 4,
        album_id: 10,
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