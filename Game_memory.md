# Memory game
This game project should be done after completing level 2.

Following the pattern from the previous game: here is the gameplay

Init phase:
* Initialize a deck of cards
* Initialize a grid
* Initialize multiple players
* Randomize N pairs by shuffling the deck, drawing N cards to a pair deck and duplicating them.
* Shuffle the deck of pairs and deal it out to the grid.

Gameplay loop:
* Draw the cards on the grid.
* When player clicks on a card, save the card number and flip that card over.
* When player clicks on another card, do the same.
* Check if card numbers match.
* If they do, remove those cards from the pair deck and grid and give them to the active player.
* If they don't, flip the cards back.
* Change active player and repeat. (Unless they can continue after getting a pair, your choice)
* When pair deck is empty, the game ends

End:
* Calculate which player has collected most pairs.
* Draw the collected cards on the screen and announce the winner
* Wait for input to start the game again.

