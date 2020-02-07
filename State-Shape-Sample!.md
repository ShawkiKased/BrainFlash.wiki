    {
      entities:
        {
          users: {
            1: {
              id: 1,
              username: "SmartGuy360",
              deck_ids: ______
            },
            2: {
              id: 2,
              username: "LearningDude01",
              deck_ids: _______
            }
          },
        {
          decks: {
            1: {
              id: 1,
              cards: _____
              category_id:____

            },
            2: {
              id: 2,
              cards: _____
              category_id:_____
            }
          },
        {
          cards: {
            1: {
              id: 1,
              deck_id:___
            },
            2: {
              id: 2,
              deck_id:___
            }
           }
          },
            categories: {
              id: 1,
              deck_ids:_____
             }
            },

        errors: {
          login: ["Incorrect username/password"],
          decks: ["Deck needs a name"],
          decks: ["Deck can't be empty"],
        },
      
        session: {
          current_user_id: __
        }
    }