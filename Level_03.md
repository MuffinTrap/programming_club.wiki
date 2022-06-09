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
To move a point around, we need it to have a velocity. Velocity means change of position over time. The unit of velocity is pixels per second, p/s. A point can have velocity in both x and y axis and thus it is useful to have the velocity to also be an array using the constants X and Y.

To move the point P1 by velocity V1 the formula is: `P1' = P1 + V1 * TIME`, where P1' is the new position. The function TIC is called every 16 milliseconds or 1/60th of a second so that is our time.

The function below moves a point by velocity and time. Notice that we use **t** as a parameter because **time()** is a function in TIC-80
```lua
function move_point(Point,Velocity,t)
	local vx=Velocity[X]*t
	local vy=Velocity[Y]*t
	Point[X]=Point[X]+vx
	Point[Y]=Point[Y]+vy
end
```
The function above does the calculation in pieces and for x and y separately. But since both Point and Velocity are arrays we can do this:
```lua
function move_point(Point,Velocity,t)
	for i=X,Y do
		Point[i]=Point[i]+Velocity[i]*t
	end
end
```

**Note!** Here is a design decision. When changing arrays in functions it can get messy if you accidentally change something you did not intend to. The move_point function changes the values in Point, but it would also make sense to return a new array with the updated values like this:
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
	move_point(Pm,Vm,t)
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
* Create functions `add_vel(V1,V2)` and `sub_vel(V1,V2)` that add and substract two velocities and return a new velocity array or modify the first parameter.
* Assign a velocity change to each button and use the functions in the input code
