# Level 3
Levels 1 and 2 have given the tools to make turn based games which react to player input and can have random elements. All kinds of puzzle and card games are examples of those kind of games. This level moves things forward and starts introducing movement and real time elements. Now the player needs to react to the game and wait for the perfect moment to act. 

This level also begins a gentle introduction to vector math, since it is essential when the movement is no longer bound to a grid. The first part of this introduction is the way x and y coordinates are bundled together in an array.

The other new thing is measuring time. So far the games have been frozen in place until player does something, but now we can have time running. Time is also used in the calculations of movement.

After this level you can create games where objects move quite freely and are affected by velocity and gravity.

## Points as arrays
Since position of objects is front and center from now on, it is useful to have better ways to handle them. So far we have kept the x and y coordinates separate, but with a larger number of objects this quickly becomes tedious and error prone. Instead, the points will be arrays with two elements or fields: X and Y, which are just constants to the indices.

The example code draws a nice scientific looking grid in blue and two points on it.
```lua
SCR_W=240
SCR_H=136

X=1
Y=2

function create_point(x,y)	
	return {x,y}
end

function draw_point(Point,color)
	local x=Point[X]
	local y=Point[Y]
	circ(x,y,2,color)
	print(x..","..y,x+4,y-4,color)
end

function draw_grid(color)
	local sz=10
	local w=SCR_W/sz
	local h=SCR_H/sz
	for x=0,w do
	 line(x*sz,0,x*sz,SCR_H,color)
	end
	for y=0,h do
		line(0,y*sz,SCR_W,y*sz,color)	
	end
end

function TIC()
	cls(9)
	draw_grid(10)
	local P1=create_point(30,40)
	local P2=create_point(50,20)
	draw_point(P1,4)
	draw_point(P2,2)
end
```

### Exercise
* Use the [https://github.com/nesbox/TIC-80/wiki/line](line()) function to connect two points with a line. Create a function `connect(P1,P2,color)` that takes two points and draws a line between them.

## Velocity as array
To move a point around, we need it to have a velocity. Velocity means change of position over time. The unit of velocity is pixels per second, p/s. A point can have velocity in both x and y axis and thus it is useful to have the velocity to also be an array using the constants X and Y.

To move the point P1 by velocity V1 the formula is: `P1' = P1 + V1 * TIME`, where P1' is the new position. The function TIC is called every 16 milliseconds or 1/60th of a second so that is our time.

The function below moves a point by velocity and time. Notice that we use **t** as a parameter because **time()** is a function in TIC-80
```lua
function move_point(Point,Velocity,t)
	local New_Point={}
	local vx=Velocity[X]*t
	local vy=Velocity[Y]*t
	New_Point[X]=Point[X]+vx
	New_Point[Y]=Point[Y]+vy
	return New_Point
end
```
The function above does the calculation in pieces and for x and y separately. But since both Point and Velocity are arrays we can do this:
```lua
function move_point(Point,Velocity,t)
	local New_Point={}
	for i=X,Y do
		New_Point[i]=Point[i]+Velocity[i]*t
	end
	return New_Point
end
```

**Note!** Here is a design decision. When changing arrays in functions it can get messy if you accidentally change something you did not intend to. That is why the functions in this guide always return a new array.
```lua
function move_point(Point,Velocity,t)
	local New_Point={}
	for i=X,Y do
		New_Point[i]=Point[i]+Velocity[i]*t
	end
	return New_Point
end
```
This example uses both ways, but you might want to decide to always use just one. Changing values in the given array means there is less to type, but making a mistake is easier. Always returning a new array means more typing, but the code looks and works the same way as if you were handling simple variables instead of arrays.

With the velocity calculation in place, we can now create a point and a velocity and apply that velocity to the point to move it around the screen.
```lua
Pm=create_point(10,60)
-- Note how we can use the same function to create a velocity array.
Vm=create_point(10,0) 

-- In TIC()
	t=1/60
	Pm=move_point(Pm,Vm,t)
	draw_point(Pm,5)
```
Now that we have separated the position and velocity of a point our input will change the velocity instead of directly changing the position of a point. The position will change over time based on the velocity. This makes movement feel smoother.
```lua
	UP=0
	DOWN=1
	LEFT=2
	RIGHT=3

	if btn(UP) then
		Vm[Y]=Vm[Y]-1
	elseif btn(DOWN) then
		Vm[Y]=Vm[Y]+1
	end
	
	if btn(LEFT) then
		Vm[X]=Vm[X]-1
	elseif btn(RIGHT) then
		Vm[X]=Vm[X]+1
	end
```
### Exercises
* Limit velocity so that the point is not able to move too fast!
* Create functions `add_vel(V1,V2)` and `sub_vel(V1,V2)` that add and substract two velocities and return a new velocity array.
* Assign a velocity change to each button and use the functions in the input code

## Acceleration as array
Similar to how velocity means change of position over time, acceleration means change of velocity over time. In the previous example our input changed the velocity with an instant acceleration of 1. To have continuous acceleration, we need to modify the velocity over time.

Simplest example of acceleration is gravity. To have a point affected by gravity we need to modify the velocity of that point over time with a constant acceleration. The example below shows how to apply acceleration. Notice that it is actually the same as the move_point function.
```lua
function accelerate(Velocity,Acc,t)
	local New_Velocity={}
	for i=X,Y do
		New_Velocity[i]=Velocity[i]+Acc[i]*t
	end
	return New_Velocity
end
```

Now we can define a gravity constant and have a point fall down.
```lua
-- Gravity point, velocity and acceleration
Pg=create_point(120,4) -- Point at the top of the screen
Vg=create_point(0,0) -- Initially no velocity
Ag=create_point(0,5) -- Y is positive since we move down on the screen

-- inside TIC()
	Vg=accelerate(Vg,Ag,t)
	Pg=move_point(Pg,Vg,t)
	draw_point(Pg,3)
```

The complete formula for point moving by velocity and gravity is: `P1' = P1 + v * t + (a * t * t) / 2`, where P1 is the initial point, v is initial velocity, a is constant acceleration and t is time. The result is the new position P1' after time t has elapsed.

In games both ways are used: if the acceleration and velocity can change because of player input or other factors, it is simpler to calculate the new position from the previous one in each frame. But if the acceleration and velocity do not change, then it is simpler (and more accurate) to calculate using elapsed time.

For example when someone shoots a projectile, it is simpler to calculate the position using elapsed time, since nothing can change the trajectory.

### Exercise
* Make the player controlled point fall under constant gravity.
* Instead of changing the velocity by pressing the keys, change the direction of gravity.

## Measuring time
To calculate how much time has been elapsed, TIC-80 provides a function [https://github.com/nesbox/TIC-80/wiki/time](time()) that returns the amount of milliseconds since the game started. To convert this to seconds, simply divide it by 1000.

To measure time between two events, we need to store timestamps. Timestamp is simply the value that time() returned when the event happened. For example to record time between button presses, you would store a timestamp when the button is first pressed. Then when that button is pressed again, you would take a new timestamp and subtract the previous one from it to know how much time has passed between the button presses.

The code example here waits for user to press the up arrow and records a time between presses:
```lua
timer_on=false
timer_start=0
between=0

function TIC()

	if btnp(0) then
		if timer_on==false then
			timer_start=time()
		else
			between=time()-timer_start
		end
		timer_on=not timer_on
	end

	cls(13)
	print("Elapsed "..time()/1000,20,20)
	print("Started "..timer_start/1000,20,30)
	if timer_on==false and between>0 then
		print("Between "..between/1000,20,40)
	end
end
```

### Exercises
* Using the same logic, record the time how long a button was down between pressing and releasing.
* Set a maximum time and draw a rectangle to indicate how long the button has been down related to maximum time

## Predetermined movement
Now we are ready to combine timing and the movement under gravity. Two examples are a rocket launching up and building speed with a constant acceleration and a cannon ball shot with a high initial velocity and dragged down by gravity.

Since the position is a function of time, we can move the time backwards and forwards at will and the objects will update their position accordingly.

For the rocket, the starting velocity is 0.0 and the acceleration is quite small along the Y-axis. For the cannonball the initial velocity is high in both X and Y axii and the gravity is high along Y axis. For both of them, we calculate the current position with the same function.

Also, surprise! We have been dealing with vectors the whole time. The function names in the example code have changed to reflect this revelation. The function `mul_vec_s(V,s)` multiplies a vector with a scalar, a.k.a number. The `calculate(Start, V, A, t)` is the main function here, which calculates the current position given a starting position, starting velocity, acceleration and time.

Pressing the left and right arrows moves time back and forth and you can see how the points move on the screen over time.
```lua
SCR_W=240
SCR_H=136

X=1
Y=2

UP=0
DOWN=1
LEFT=2
RIGHT=3

function draw_point(Point,color)
	local x=math.floor(Point[X])
	local y=math.floor(Point[Y])
	circ(x,y,2,color)
	print(x..","..y,x+4,y-4,color)
end

function create_vec2(x,y)
	return {x,y}
end

function add_vec(V1,V2)
	local New_Vec={}
	for i=X,Y do
		New_Vec[i]=V1[i]+V2[i]
	end
	return New_Vec
end

function mul_vec_s(Vec,s)
	local New_Vec={}
	for i=X,Y do
		New_Vec[i]=Vec[i]*s
	end
	return New_Vec
end

-- P2=P1+v*t+(a*t*t)/2
function calculate(Start,Velocity,Acc,t)
	local New_Pos={}
	local t2=t*t
	-- At2=a*t*t
	local At2=mul_vec_s(Acc,t2)
	-- At205=At2/2
	local At205=mul_vec_s(At2,0.5)
	-- v*t
	local Vt=mul_vec_s(Velocity,t)
	-- VA=Vt+At205
	local VA=add_vec(Vt,At205)
	-- P2=P1+VA
	local P2=add_vec(Start,VA)
	return P2
end

Rocket_start=create_vec2(120,SCR_H-4)
Cannon_start=create_vec2(20,SCR_H-4)

Rocket_V=create_vec2(0,0)
Rocket_A=create_vec2(0,-2.5)

Cannon_V=create_vec2(8,-20)
Cannon_A=create_vec2(0,3.0)

elapsed=0
tick=20

function TIC()
	if btn(RIGHT) then
		elapsed=elapsed+tick
	end
	if btn(LEFT) then
		elapsed=elapsed-tick
		if elapsed<0 then
			elapsed=0
		end
	end
	
	local seconds=elapsed/1000
	
	local Rocket_P=calculate(
		Rocket_start,Rocket_V,Rocket_A,seconds)
	local Cannon_P=calculate(
		Cannon_start,Cannon_V,Cannon_A,seconds)
	
	cls(0)
	print("Elapsed "..seconds,10,10,4)
	
	draw_point(Rocket_P,2)
	draw_point(Cannon_P,5)
end
```

### Exercises
* Add a third point
* Notice when the cannon ball hits the ground.
* In addition to drawing the positions, draw the cannon ball trajectory with `line()`, using a for loop to iterate over the elapsed time
* Make your version of the [Lunar Lander game](Game_lander)

## Game Objects
As before, if we want more than 2 objects having position and velocity, we need to use arrays. But should there be an array for positions and another for velocities? Should there be an array of arrays with X, Y, VelX, VelY?

There is a way to have one big array, but at the same time to keep positions and velocities separate. The way to do this is to use the Tables in Lua as maps. A map is a data structure where each field (data) is assigned an unique key. Then we use that key to get the data, similarly to indexing an array with a number.

A game object is a Table containing both a Position array and a Velocity array. The syntax for mapping the data to keys is: `{key=data}`. Our keys are **position** and **velocity**. Syntax for accessing data in a Map is: `object.key`

This example shows how the code becomes simpler and more general when using game objects.
```lua

-- Vector
X=1
Y=2

function create_vec2(x,y)
	return {x,y}
end

function add_vec2(V1,V2)
	local V={}
	for i=X,Y do
		V[i]=V1[i]+V2[i]
	end
	return V
end

-- Points
function draw_point(Point)
	circ(Point[X],Point[Y],2,4)
end

-- Game Object
function create_game_object(Pos,Vel)
	return {position=Pos,velocity=Vel}
end

function draw_game_object(Object)
	draw_point(Object.position)
end

function update_game_object(Object)
	Object.position=add_vec2(
		Object.position,Object.velocity)
end

-- Game code
Player={}

function init()
	local Pos=create_vec2(40,50)
	local Vel=create_vec2(0.4,0)
	Player=create_game_object(Pos,Vel)
end

-- Start
init()
function TIC()
	update_game_object(Player)

	cls(0)

	draw_game_object(Player)
end
```

## Starfield
Now that we have game objects, we can put them all in an array. We can also customize them by adding more fields to them. To add a color to a game object you can simply write `Object.color=4`. This creates a new field **color** and assigns to it.

To create a moving starfield, we init an array full of Stars. Each Star is a game object with the extra field color. When a Star moves out of the screen, we create a new one to a randomized location.

Since Stars are game objects and have position and velocity, we can use the update_game_object(Obj function to update their positions.

```lua
--[[ Code of the previous examples here ]]--

-- Game code
Stars={}
MIN_SPEED=0.3
MAX_SPEED=6.0

--[[ 
Returns a game object with
an extra field color
]]--

function random_star(begin_x,end_x)
	local x=math.random(begin_x,end_x)
	local y=math.random(SCR_H)
	local vx=MIN_SPEED+math.random()*(MAX_SPEED-MIN_SPEED)
	local Pos=create_vec2(x,y)
	local Vel=create_vec2(vx,0)
	local color=math.random(4)
	local Object=create_game_object(Pos,Vel)
	
	Object.color=color
	return Object
end

function update_stars()
	for i=1,#Stars do
		local Star=Stars[i]
		update_game_object(Star)
		
		if Star.position[X]>SCR_W then
			Stars[i]=random_star(-1,-1)
		end
	end
end

-- Color is 1-4, and
-- we want the stars to be bluish
function draw_stars()
	for i=1,#Stars do
		local S=Stars[i]
		local x=S.position[X]
		local y=S.position[Y]
		rect(x-1,y-1,2,2,8+S.color)
	end
end

function init()
	for i=1,40 do
		Stars[i]=random_star(0,SCR_W)
	end
end

-- Start
init()
function TIC()
	update_stars()

	cls(0)
	
	draw_stars()
end
```
### Exercises
* Instead of always checking if the star is outside the right border, look at the velocity of the star and choose the check based on that. Stars going right check against right border, stars going up check against top etc.
* Make the direction of stars into a variable and check that all four main directions work.
* Change the direction of new stars by pressing the arrow keys. When a new star is created, it starts to move to that direction. You need to adjust the starting border too.
* Instead of stars starting from the border, make them start from the center and move to a random direction outwards. Here you can use the point_in_rect() check again to notice when star goes outside the screen.