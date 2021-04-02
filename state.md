    entities: {
      patterns: {
          1: {
            id: 1,
            title: 'cat',
            authorId: 5,
            imgUrl: 'imgur.com/cat'
          }
        },
        users: {
          5: {
            id: 5,
            username: 'anon',
            imgUrl: 'imgur.com/anon',
        },
        ui: {
          loading: [true/false],
        },
        errors: {
          login: ['Incorrect username or password'],
          imgUpload: ['File could not be uploaded']
        },
        session: {
          currentUserId: 7
        }

