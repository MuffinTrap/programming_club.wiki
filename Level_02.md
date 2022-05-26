# Level 2
In level 1 all the programs have a single thing or a few different things. The first thing in level 2 is how to have multiple game objects, while simultaneously not having much more code. Using only level 1 material it would be possible to do a card game with all the 52 cards, but it would take excessive time to write, since each of the cards would have to be handled separately in all different cases. Even drawing all 52 cards on the screen would require 52 lines of code.

But as was done in the button input example, the cards only differ by number and symbol, they are not unique. By changing the values of number and symbol variables, we can draw all the cards using the same card() function. In the input example the variables changed on input, but it is also possible to change them using code and to do that repeatedly over a given range.

In this level is also shown how to keep track of and manage such a large number of cards by creating card objects. And also how to move and animate them by measuring time.

## Ways of repeating code
However before drawing any cards, the following example shows how to re-use a line of code: how to execute it multiple times. When the TIC-80 runs our code, it calls the TIC() function each frame and then goes line by line until the end. Each line is only handled or executed once. But to repeat a line multiple times, we need a way to either go back or to keep executing a line for certain time.

This example shows different ways to print numbers from 1 to 5 in the command line using trace()
* Manually: just repeating code manually. Notice how the same 2 lines are repeated.
* Goto: this is the most basic and ancient way of repeating code. The danger here is that it is very easy to get stuck and loop endlessly, if one forgets to increase and check after each loop. The **goto** "jumps" the execution to the given label. In this case it is similar to rewinding or going back in video. But the label can be anywhere in code, which makes **goto** cursed (meaning that it has only a few very special cases where it is useful).
* Recursive call: this is the so called functional way to repeat code. A function containing the code is called and that function calls itself if the loop counter has not reached the max value. Here also it is very easy to forget to increase and check the counter and get stuck forever. In functional programming languages this might be the only way to repeat code. There are cases where recursion is the correct choice, especially when implementing algorithms.
* for-loop: this method uses a `for variable=initial value, end value do <code> end`construct, that is similar to **if** to repeat the code. Between for and do, a new local variable is given the starting value and after a comma the max value is given. The for loop then executes the code and increases the variable by one(1) until it reaches the given max value. This way is the safest since the for loop always ends and the programmer does not have to remember to write the code for increase and check. For this reason **you should always use a for loop if possible.**

The main purpose of this example is to show different ways to do the same thing, but the only thing you need to remember is the for loop.
```lua	
function TIC()
	--Trace numbers from 1 to 5
	local start=1
	local max=5
	
	
	-- Manually
	trace("Manual",12)
	local number=start
	
	trace(number)
	number=number+1
	trace(number)
	number=number+1
	trace(number)
	number=number+1
	trace(number)
	number=number+1
	trace(number)
	number=number+1
	
	
	-- Using goto
	trace("goto",12)
	number=start
	
	::loop::
	trace(number,2)
	number=number+1
	
	if number<=max then
		goto loop
	end
	
	
	-- Using a recursive function
	trace("Recursion",12)
	number=start
	function looper(number,max)
		trace(number,3)
		if number<max then
			looper(number+1,max)
		end
	end

	looper(number,max)
	
	
	-- Using a for loop
	trace("for loop",12)
	for index=start,max do
		trace(index,4)
	end
	
	exit()
end
```
### Exercises
* Change the code to trace the numbers from -2 to 2
* Save your work and try to get stuck in an endless loop in different ways. You need to close the TIC-80 when that happens.
* Try using the for loop to draw multiple circles on the screen. Tip: use the changing variable as the x-coordinate.

## For loop
As said in previous example, the for loop is the default way of repeating code. The basic version demonstrated has an initial value given to the loop variable, that increases by one until it reaches maximum value. The for loop is also able to increase the value by more than one and is even able to decrease it. This is done by specifying the value of **step** that is added to the loop variable.
The for loop is very robust and does not get stuck in endless loop even if the loop variable would never reach the maximum value. Also the code inside the loop is not executed if the initial value is already larger than the end value.
The complete syntax and logic of the for loop is:

```lua
for loop_variable=initial_value, end_value, step do
	--code
end
```

1. Create a local loop variable. This variable is only usable between **for** and **end**.
2. Set the value of the loop variable to the initial value.
3. Compare the value of the loop variable to the end value.
4. If loop variable will never reach the end variable or has gone past it, go to end.
5. Otherwise, execute the lines of code.
6. Add the value of **step** to loop variable.
7. Go back to 3 and repeat.

Here are some for loops. Add them one by one and before running the code try to guess what will appear.
```lua
function TIC()
	trace("loop1",2)
	for i=0,1,1 do
		trace(i)
	end
	
	trace("loop2",3)
	for i=0,-1,-1 do
		trace(i)
	end
	
	trace("loop3",4)
	for i=1,7,2 do
		trace(i)
	end
	
	trace("loop4",5)
	for i=0,10,-1 do
		trace(i)
	end
	
	trace("loop5",6)
	for i=5,0,-1 do
		trace(i)
	end
	
	trace("loop6",7)
	for i=10,10,1 do
		trace(i)
	end
	
	trace("loop7",8)
	for i=1,10,20 do
		trace(i)
	end
	
	exit()
end
```

### Exercises
* Try to create a for loop as a function by using **goto**, labels and if checks. Test that your loop works the same way as the ones in the example. The function signature should be `function goto_for(start,end,step)`
* Trace numbers from 1 to 10 using a for loop, but use a different trace color for even and odd numbers. Tip: to check if number is even, use the % (modulo operator) like this: number%2

## Looping from zero
When drawing objects on the screen, it is very useful to use a for loop where the initial value is zero. This way the first object can be drawn on the starting position and the rest of the objects relative to it.
The technique uses the loop variable as an index that is used to multiply the dimensions of the objects. Since it starts from zero the first multiplication will produce zero. For example when drawing a hand in poker, containing five identical cards, to a location (hand_x,hand_y) the for loop would look like in the example.

Notice how the end value is 4, since the zero is included. The first card is drawn to (hand_x,hand_y), the second to (hand_x+1*CARD_WIDTH, hand_y) and so on. When done this way, the CARD_WIDTH can be changed without cards getting overlapped.

```lua
CARD_WIDTH=24
CARD_HEIGHT=32

function card(x,y, number, symbol)
	--card drawing code
end

function TIC()
	local hand_x=20
	local hand_y=20
	for index=0,4 do
		card(hand_x+index*CARD_WIDTH, hand_y, 1, HEART)
	end
end
```
### Exercises
* Create a `function draw_hand(x,y)` that draws a hand of cards to given (x,y) coordinates
* Using the index twice in the for loop, make the number on the card to increase to create a straight flush. Give the starting number as parameter to the draw_hand(...) function.
