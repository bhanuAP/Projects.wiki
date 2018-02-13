## Properties
`players` _is an object which consists details of each player_

`Path` _is a model which holds rooms and its endpoints_

`turn` _indicates the current player's index_

`numberOfPlayers` _consists of number of players playing in game_

`Suspicion` _is a model which holds combination, suspector, canceller and cancellation card_

`currentSuspicion` _holds the current suspicion that has been raised_

`CardHandler` _is a model which holds all types of cards_

`gameStatus` _indicates the status of the game_

`murderCombination` _holds the winning Combination (which is murder combination)_

`currentDiceValue` _holds the dice value that has rolled currently_

`currentAccusation` _holds the current accusation that has been raised_



## Methods

`addPlayer` _adds a new player to the game_

`havePlayersJoined` _checks if all players have joined the game or not_

`start` _generates a murder combination and distribute remaining cards to players_

`getGameStatus` _gives current game status_

`rollDice` _generates random number ranging in between 1-6_

`validatePosition` _validates the given position_

`changePlayerPosition` _updates the position of the Player_

`suspect` _creates a suspicion with suspector and the combination_

`cancelSuspicion` _checks if the given card is included in suspicion combination or not_

`canSuspect` _verifies that the given combination is valid or not_

`getSuspicion` _gives the current suspicion combination_

`getCanceller` _gives the canceller of the suspicion raised_

`canAccuse` _checks if the player can accuse or not and also verifies accusation combination_

`accuse` _changes the game status or deactivates player_

`changeGameStatus` _changes the game status_

`deactivatePlayer` _deactivates the given player_

`changeTurn` _changes the current player and also clears currentSuspicion_

`getNextPlayer` _gives next player that has to play_
