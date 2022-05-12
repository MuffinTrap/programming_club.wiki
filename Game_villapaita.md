# Sakarin villapaita peli (Sakari's Wool Shirt Game)
This game project utilizes everything from Level 1. It is a simple game with just one feature and two states.

In addition to programming, in this project you will also learn basics of game design and some graphics tips.

The idea of this game is simple. Sakari is feeling cold and player needs to help them by putting a warm woollen shirt on them.

When doing a game, you can break the process down to phases:

1. List the features of the game. What needs to be programmed?
2. List the graphics needed. What can be drawn with sprites and what is easier to draw with drawing functions?
3. Implement the features, use debug graphics to verify that everything works correctly.
4. Add the graphics (and remove the debug graphics)
5. Make sure player understands what to do.
6. Add _juice_ and decorations to make the game look and feel better.

## List of features.
* Sakari can feel cold or warm. Initially Sakari feels cold.
* Player can use the mouse.
* Cursor is drawn on the mouse position.
* Sakari is drawn.
* Shirt is drawn.
* If player presses mouse button down while cursor is on the shirt, the shirt starts to move with the mouse cursor.
* When player is dragging the shirt and releases the left mouse button, the shirt no longer moves with the mouse cursor.
* When player is dragging the shirt and the shirt is in correct position over Sakari, the shirt snaps into position.
* If player lets go of the left mouse button when shirt is snapping to position, Sakari is no longer cold.
* If shirt is removed by dragging, Sakari feels cold again.

## List of graphics
* Sakari
* Wool shirt
* Hand shaped mouse cursor, open and closed hand.

## Implementing the features
* Start with the mouse cursor. Draw a rectangle on where the cursor is and have the rectangle change color when left mouse button is held down. Prevent the cursor from leaving the area so that the wool shirt will not end up out of view later.
* Add the position and size of the shirt. Draw a rectangle to show the position of the shirt.
* Check that you can correctly detect when the cursor is over the shirt by changing the color of the shirt.
* Add two variables that records where on the shirt the cursor is on x and y axii. Using this information implement the dragging of the shirt. When shirt is being dragged, draw it relative to the mouse cursor using the variable.
* Add target area position and size. Check that you can detect when the shirt is positioned correctly relative to the target area. Easy way is to check if the upper left corner aka the position of the shirt is inside the target area. Change the color of target area when this happens.
* When shirt is inside the target area, snap it to the final position. If the shirt is dragged outside the target area, start following the mouse cursor again.
* Add a variable detecting if the shirt has been placed correctly. When the shirt has been released in the correct position, change the screen clearing color.
* Make sure you can start dragging the shirt again after placing it in the correct position and that the background color changes when you do.

## Draw the graphics in the sprite editor
* Use warm colors such as red, orange and yellow for the shirt. Make sure the dimensions of the shirt sprite match the size of the shirt in game.
* To emphazise that Sakari is cold, draw him using cool blue colors. Add a white shirt to make him stand out from the background. You can naturally draw _Sakari_ and their shirt to be something else entirely. Just make sure that Sakari's shape matches that of the shirt.
* Draw the cursors.

## Make sure that player understands what to do
* You can use text, but text is always language dependent. Instead try to make the purpose clear using colours and shapes.
* For example, you can draw a circle around the cursor until player starts moving it to draw attention to it.
* After player starts moving the cursor, draw the attention to shirt by drawing a circle around it.
* And finally, when the shirt has been grapped, draw the circle around Sakari.

## Add juice and decorations
* Juice is anything that makes the game feel and look more interesting and more alive.
* In this game you can enhance the feeling of coldness by using a blue background and drawing thin, sharp shapes over it to capture the feeling of ice.
* Similarly, when the shirt has been placed, use soft shapes and warm colours to create a feeling of warmth and safety.
