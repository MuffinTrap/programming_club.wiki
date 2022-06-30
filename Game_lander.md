## Lunar Lander
In Lunar Lander the player has one job. Use the landing thruster to slow down a spaceship just enough so that it lands safely on a surface. If thruster is fired too little or too early, the ship crashes. If fired too much then the ship escapes from gravity or fuel runs out.

### Features
* A ship falls under gravity down towards a landing site.
* Pressing a button fires the landing thruster, giving acceleration away from the surface.
* Optional: The thruster does not instantly work at full power when pressing the button, but takes a few milliseconds to reach max acceleration.
* Firing the thruster consumes fuel. If fuel runs out, the thruster stops working.
* If the velocity of the ship is under a treshold when making a contact with the ground, player wins.
* If the ship hits the ground too fast or escapes gravity, the player loses.
* Thrust level, velocity and fuel amount are visible on the screen.
* Optional: fuel amount, gravity and the height of the landing area are randomized every time player wins.

### Graphics
* Ship
* Landing area
* Stars

### Implementing the features
* Declare variables for: starting position, gravity, landing site position, fuel amount.
* Write the update of ship's position
* Draw the ship as a point and the landing site as a line.
* Notice when ship position becomes equal with or goes under landing site height
* Based on the ship velocity on contact, change state to Win or Lose.
* Wait for input to start game again.
* When game starts, confirm that the game is winnable by calculating the ship starting position from the landing pad using constant acceleration. Give the player a bit more fuel than was needed to reach the starting position.
* Add input for controlling the thruster. When a key is down, acceleration is = thruster acceleration + gravity.

* Add an indicator to the screen showing the fuel amount. Text or a rectangle.
* Add an indicator showing the ship velocity.
* Draw the ship with a sprite or drawing functions
* Draw the thruster exhaust using sprites or drawing functions
* Randomize and draw terrain on both sides of landing area using line() or tri()
* Draw stars on the background






