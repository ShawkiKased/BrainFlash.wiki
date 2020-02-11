## FRONTEND ROUTES


* `Root`
    * `App`
        * `NavBar`
        * (main component goes here)
        * `Footer`

Routes below will be used to render components between` NavBar` and `Footer`

* `/`
    * `Splash`
    * `/login`(via models)
        * `SessionForm`
    * `/signup`(via models)
        * `SessionForm`

------To be edited later-----------
* `/studyhall`
    * `DeckIndex`
        * `Cards`
* `/users/:userId`
    * `ProfileComponent`
    * `DeckIndex`
        * `Cards`
* `/decks/new`
    * `DeckForm`
* `/decks/deckId`
    * `DeckShow`
* `/decks/deckId/edit`
    * `DeckForm`
