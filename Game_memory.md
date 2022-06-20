# Memory game
This game project should be done after completing level 2.

## List of features
* Cards are drawn on a grid (a grid rectangle can be larger than a card)
* Pairs and their positions are randomized
* Players take turns to click on the cards using the mouse
* When cards are clicked, they flip over.
* Discovered pairs are removed and given to the finding player
* After the grid is clear, the winning player is announced.

## List of graphics
* Cards: symbols, numbers and backside
* Mouse cursor (can be different for each player)

## Implementing the features
1. Init the game:
* Initialize a deck of cards.
* Initialize a grid.
* Draw a debug grid.
* Add mouse input to the grid and test it.
* Initialize multiple players. Add a hand array for each player.
* Randomize N pairs by shuffling the deck, drawing N cards to a pair deck and duplicating them.
* Shuffle the deck of pairs.
2. Implement the game loop:
* Draw the deck of pairs on the grid.
* Add collision detection between cursor and a card.
* Add flipping the cards over with mouse button.
* Keep track of the flipped cards, A and B.
* When A and B are the same card number, copy them to the player's hand and replace them in the pair deck with zeros.
* Optional: Draw the hand or score of each player on the borders of the screen.
* Keep track of active player and change it when A and B are not the same number.
* When all pairs are found, or when the deck of pairs is all zeroes, the game ends.
3. Draw an end screen:
* Show the pairs found by each player.
* Show the winning player.

4. Extras
* Add buttons to change the number of players before the game starts.
* Add a button start the game. This can also be shown on the end screen to return back to player amount selection.


## Make sure players know what is going on.
* Assing each player a color.
* Use this color in drawing the player cursor, in drawing their score and draw a border around the card the cursor is hovering over.
