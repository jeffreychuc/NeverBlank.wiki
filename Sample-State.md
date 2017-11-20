Sample State

        {
          entities: {
            notes: {
              1: {
                id: 1,
                notebook: {title: "Lorem"},
                title: "Lorem ipsum dolor sit amet",
                body: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
                tags: "first tag"
              },
              2: {
                id: 2,
                notebook: {title: "Ipsum"},
                title: "Lorem ipsum dolor sit amet",
                body: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
                tags: "second tag"
              },
            notebooks: {
              1: {
                id: 1,
                title: "Lorem"
              },
              2: {
                id: 2,
                title: "Ipsum"
              },
              3: {
                id: 2,
                title: "Dolor"
              }
            },
            tags: {
              1: {
                id: 1
                name: "first tag"
              },
              2: {
                id: 2
                name: "second tag"
              },
              3: {
                id: 3
                name: "third tag"
              }
            }
          },
          errors: {
            notes: ["Note must have a title"],
            notebooks: ["Notebook must have a title"],
            tags: ["Tag must have a title"],
            session: ["Username/password is invalid!"]
          },
          session: {
            currentUser: {
              id: 1,
              username: "jeffreychuc@gmail.com"
            }
          }
        };