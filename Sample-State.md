```javascript
{
  entities: {
    photos: {
      1: {
        id: 1,
        title: "small frog",
        description: "a photo of a tiny frog",
        userId: 1,
        albumId: 1,
      },
      2: {
        id: 2,
        title: "big frog",
        description: "a photo of a large frog",
        userId: 3,
        albumId: 1
      },
      3: {
        id: 3,
        title: "medium frog",
        description: "a photo of a regular sized frog",
        userId: 25,
        albumId: null,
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
    taggedPhotos: {
      2: {
        id: 2,
        photoId: 2,
        tagId: 34,
      }
    },
    tags: {
      3: {
        id: 3,
        name: "frog",
      }
    },
    photosAlbums: {
      5: {
        id: 5,
        photoId: 4,
        albumId: 10,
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