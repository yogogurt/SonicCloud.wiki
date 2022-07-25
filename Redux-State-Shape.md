## SonicCloud State Shape
```js
store = {
    session: {},
    currentUser: {
      songDetail: {
          songId: {
                  id,
                  userId: {userData of author},
                  title,
                  description,
                  album: {
                      albumId,
                      user: {userData of author}
                  }
                  comments: {
                      commentId: {
                              commentData,
                              user: {userData of author}
                      },
                  }
          }
      },
       album: {
          id: {
              albumId,
              userId: {userData of author},
              title,
              description
          },
      }
    }
}
```