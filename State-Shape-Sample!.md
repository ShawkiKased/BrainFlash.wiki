    {
      entities:
        {
          users: {
            1: {
              id: 1,
              username: "SmartGuy360",
              deckIds: ______
            },
            2: {
              id: 2,
              username: "LearningDude01",
              deckIds: _______
            }
          },
        {
          decks: {
            1: {
              id: 1,
              cards: _____
              categoryId:____

            },
            2: {
              id: 2,
              cards: _____
              categoryId:_____
            }
          },
        {
          cards: {
            1: {
              id: 1,
              deckId:___
            },
            2: {
              id: 2,
              deckId:___
            }
           }
          },
            categories: {
              id: 1,
              deckIds:_____
             }
            },

        errors: {
          login: ["Incorrect username/password"],
          decks: ["Deck needs a name"],
          decks: ["Deck can't be empty"],
        },
      
        session: {
          currentUserIid: __
        }
    }