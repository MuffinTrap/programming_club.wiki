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

## Card trick
Before moving on to draw more cards and hands, it is useful to be able to represent any card with a single number. This is possible because 
* all the cards are different
* there are exactly 52 cards
* all the suits have the same set of values
* all the values in a suit are sequential
Given these conditions we can assign a unique number to each card:

| Cards | A | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | J | Q | K |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hearts | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| Diamonds | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 | 23 | 24 | 25 | 26 |
| Clubs | 27 | 28 | 29 | 30 | 31 | 32 | 33 | 34 | 35 | 36 | 37 | 38 | 39 |
| Spades | 40 | 41 | 42 | 43 | 44 | 45 | 46 | 47 | 48 | 49 | 50 | 51 | 52 |

The trick is to find a way to change the unique number back to suit and value, to calculate them from the unique number.

We can see that numbers 1 to 13 are Hearts, 14-26 are Diamonds and so on. A simple way to calculate the suit would be.
```lua
HEART=0
DIAMOND=1
CLUB=2
SPADE=3
function get_suit(card_number)
	if card_number>=1 and card_number<=13 then
		return HEART
	elseif -- etc.
end
```
But since every suit has the same number of cards and we have started the suits from 0, we divide the number by 13 and round down using `math.floor`
```lua
function get_suit(card_number)
	return math.floor((card_number-1)/13)
end
```
This works because for numbers 1-13 the result will be 0, since dividing any number between 0 and 12 by 13 will be less than one. And for 13-25, the result will be between 1 and 2, but never 2.

Using the suit calculation, we can get the value of the card. For the suit of hearts, the value is simply the card number. For the other suits, the trick is to remove the effect of the suit on the card_number. This is done by multiplying the suit by 13. Since heart suit is 0, this has no effect on that. For Diamonds it will substract 13 from the card number and the remaining number is the value of the card.
```lua
function get_value(card_number)
	local suit=get_suit(card_number)
	local suit_offset=suit*13
	return card_number-suit_offset
end
```

The functions above work, but are a bit longer than necessary. The versions below produce the same results using integer division and modulo. Integer division is same as division and the result is rounded down. Modulo is integer division, but it returns the part left over: the remainder.
For example `7/5` with integer division is 1 (7 divided to 5 is a bit more than 1, or 5 fits only once in 7) and with modulo is 2 (the result of integer division multiplied by 5 subtracted from 7)
```lua
-- Integer division is //
function get_suit(card_number)
	return (card_number-1)//13
end
-- Modulo is %
function get_value(card_number)
	return (card_number-1)%13
end
```
### Exercise
* Create a new function `get_card_number(suit,value)` that takes suit and value as parameters and returns the card number.
* Create a new function `draw_card_number(x,y,card_number)` to draw the card indicated by the card number. This function should call your earlier function `draw_card(x,y,suit,value)` after you have calculated the suit and value

## Hands of Cards
With the help of for loop, we can draw a sequence of cards to create a hand of 5 (or more) cards. But if, as often happens, the cards are not in sequence, the for loop is not much use. To draw a hand of A♥️, K♠️, 10♦️, 7♣️, J♣️ you would need to have a separate variable for them all:
```lua
card_1=get_card_number(HEART,1)
card_2=get_card_number(SPADE,13)
-- etc...
draw_card_number(x+CARD_WIDTH*0,y,card_1)
draw_card_number(x+CARD_WIDTH*1,y,card_2)
-- and so on...
```
Now imagine having a 4 player card game, with a hand size of 7 or more! Or having to write `function draw_hand(x,y,card_1,card_2,card_3,card_4,card_5,card_6)`.

We clearly need a way to represent a collection of arbitrary card numbers, that is also easy to traverse with the for loop. The way to do this is called an **Array**.

Virtually every programming language has a way to declare Arrays or something similar to them. In Lua the way to declare an array of 5 values is to write:
```lua
Hand={25,6,3,12,15}
```
This assigns a table containing five numbers to a variable named **Hand**. Notice how the values of the table are surrounded by curly brackets. To access the values in the table we need to give an index into the table. In Lua the first index is 1. (In many other languages, the first index is 0).

| **Table of card numbers**| |
| --- | --- |
| *Index* | *Value* |
| 1 | 25 |
| 2 | 6 |
| 3 | 3 |
| 4 | 12 |
| 5 | 15 |

The way to index into a table and to get the corresponding value is `Table_name[index]`. Here notice the square brackets. To get the card numbers of this hand we use indices starting from 1:
```lua
card_1=Hand[1]
card_2=Hand[2]
-- and so on.
```

One more important feature of tables is that you can get the size of the table, which is the amount of values in it, by using the **#** operator. Here the variable card_amount will have the value 5.
```lua
card_amount=#Hand
```

Now that we know how to create tables, index into them and know their size, it becomes feasible to store and display hands of cards using them and for loops:
```lua
Hand={25,6,3,12,15}
for card=1,#Hand do
	draw_card_number(x+CARD_WIDTH*(card-1),y,Hand[card])
end
```

### Exercise
* Test what happens if you index *outside the array*, by giving a number other than 1-5.
* Write function `draw_hand_table(x,y,Hand)` where the Hand parameter is a table containing card numbers

## Tables as Arrays
As seen in the previous example, Lua has tables that are declared with curly brackets and values. Declared in this way, the table acts as an indexed array. Tables can do many other things too, and future examples will show how. For now though, we are only concerned with using them as arrays.

In the previous example we declared an array of 5 values and did not change it. However the size of an array can change and the contents can be modified.

To declare an empty array just write the curly brackets without any values in between:
```lua
Array={}
```

You can think of this as an array that has no values or as an array of very large size, where every value is the special value *nil*. To add values to the array, we use the indexing operator again. To set the value at index to 20, we write:
```lua
Array[1]=20
```
If there already is something at index 1, it is overwritten. You can insert values into any index, in any order. Any indices that are not inserted into, remain at the value **nil**.
```lua
Array[1]=20
Array[3]=53
```
The # operator gives the array size by starting from index 1 and checking how many indices after that are not nil. So here #array would return 1, even when there is value also at index 3.

Other special thing about arrays is that if you give an array as a parameter to function, and then change the array inside the function, the change persists after the function ends. What this means is that unlike numbers, which are copied when given as parameters, the array is not copied but the parameter is a reference to the array. In a way, what the function receives is the address of the array and not the array itself.

For this reason we are using a capital initial letter in variable names that contain arrays. This is to help you remember which variables are arrays and which are numbers. Lua itself sets no rules how the variables should be named, this is just a convention to help a human to read the code and to avoid mistakes. Similarly how we have written the card symbol names in all caps, the different ways to name variables helps reader to spot errors.

For example there could be function that clears an array by setting every value to 0.
```lua
function set_to_zero(Array)
	for i=1,#Array do
		Array[i]=0
	end
end
Values={40,30,55}
for i=1,#Values do
	trace(Values[i])
end
set_to_zero(Values)
for i=1,#Values do
	trace(Values[i])
end
function TIC()
	exit()
end
```

If you want to remove a value from array, for example when player plays a card from their hand, set that index to the special value **nil**. Make sure to always remove the last one so that the # operator will return the correct size. 
Here are two functions that could be useful in a card game. The first one swaps two cards around. The second removes the card at given index by swapping it to last place and then setting it to nil.

```lua
function swap(Array, index_a, index_b)
	local temp=Array[index_a]
	Array[index_a]=Array[index_b]
	Array[index_b]=temp
end

function remove(Array, index)
	swap(Array, index, #Array)
	Array[#Array]=nil
end

function trace_array(Array)
	for i=1,#Arraydo
		trace(Array[i],4)
	end
end

local Cards={13,23,21,12,3}

trace_hand(Cards)
swap(Cards,1,5)
trace("after swap:",5)
trace_array(Cards)
remove(Cards,2)
trace("after remove:",2)
trace_array(Cards)
function TIC()
	exit()
end
```
### Exercise
* Write function `add(Array, value)` that adds a value as the last one in the given array
* Write function `contains(Array, value)` that returns true if the given value is in the array. And returns false if not.
### Extra detail
* Arrays and the operations applied to them are a core topic in Computer Science. Read about algorithms from [Computer Science Field Guide](https://www.csfieldguide.org.nz/en/chapters/algorithms/whats-the-big-picture/)

## Multiple arrays
In a card game there is usually the main deck from which the cards are dealt to players. In code we can represent the deck and players' hands as arrays. When moving a value from one array to another it is important to remember to delete or otherwise remove it from the source array so that you don't end up with duplicates.

When cards are dealt from the deck they are moved to hand arrays. Since arrays can change their size dynamically, this can be done be replacing the removed cards with **nil**, effectively making the array shorter. Another way is to define a constant value to represent "no card". In our card system it is natural to use value 0 as the "no card" indicator, since it is not a card_number.

Both ways are valid, but the main thing is to choose one and stick to it! And whichever way you choose, it is a great idea to write helper functions to handle the actions that can be performed on arrays so that you don't have to manage indices and nil values in your game logic. The example below uses **nil**.

In addition to the functions `add`, `remove` and `swap`, we need `move`, which moves a given value from one array to another. And a `contains`  which returns true if given value is in the given array. Notice how the move uses the other functions instead of repeating code. It also does not have to know whether the other functions use **nil** or 0 to represent "no value".

**Note!** If you simply would assign an array variable to another array variable, it would only assign the **adress** of that array, similarly to when an array is given as a parameter to a function. After such assignment, both variables point to the same array. Try it yourself ;)

```lua
function contains(Array, value)
	for i=1,#Array do
		if Array[i]==value then
			return true
		end
	end
	return false
end

function move(Source, Destination, value)
	if contains(Source,value) then
		remove(Source,value)
		add(Destination,value)
	end
end
```
### Exercises
* Our `add` puts the value in the end of the array. Write function `wedge(Array,value,index)` which inserts the value at the given index. Make sure to move the existing values out of the way and maintain their order.
* Our `contain` only tells whether the value is in an array or not. Write function `find(Array, value)` which returns the index of the value if it is in the array. If the value is not in the array, it should return 0. (Later on, depending on your program and data, it could return -1 or **nil** as well.)

## Making a mess
If you would know which cards are dealt to the players in a card game, someone could call that cheating! An essential part of games is luck and surprises. In computer terms, this means random numbers. Using random numbers, we can deal cards to players in random order or shuffle the deck before dealing.

Lua supports generating random numbers using the function `math.random`. The "math" prefix means that it is a part of the Lua's standard math library. The function accepts different amount of parameters for different use cases. Calling it with a single parameter returns a number between 1 and that number. Calling it with two numbers returns a random number between those numbers.

The example code tests the random number generator using our existing card functions. Pressing a key will randomize a new card and show it.
```lua
card_number=1
function TIC()
	cls(13)
	if btnp(0) then
		card_number=math.random(52)
	end
	print("Card number: "..card_number,10,10)
	draw_card_number(10,30,card_number)
end
```
The random number function does not know about previous numbers and might return the same number again sooner or later. So when you want to shuffle the deck, it is not a good idea to add 52 random card numbers to the deck array. A better idea is to add all cards from 1 to 52 and then shuffle the cards around.

We already have the `swap` function and we can use the random generator with that to shuffle the deck. The example creates a deck with all the cards and then calls the swap function 200 times with random indices.
```lua
Deck={}
for i=1,52 do
	Deck[i]=i
end
for i=1,200 do
	local s1=math.random(#Deck)
	local s2=math.random(#Deck)
	swap(Deck,s1,s2)
end
```
### Exercises
* Create a deck and deal from it to two players, 5 cards each. Draw the hands on the screen.
* When a button is pressed, have the deal happen again.
* When another button is pressed, reset the state. When pressed again, deal the cards out one at a time; one press = one card dealt.

## ...and cleaning it up
When you have dealt cards to the players, it is handy to get them sorted. Sorting values is a long studied problem in computer science and there are multiple ways to do it. An algorithm called Quicksort is usually the best, but this example will show a simpler (and slower) one called Bubble sort.

When sorting an array the main idea is to compare values to each other and swap them around until they are in order. Meaning that the smallest value is at index 1 and the largest value is at the largest index. The starting state of the array can be anything from already sorted to being in reverse order. Also an array might contain the same value multiple times.

The bubble sort works by comparing adjacent values and swapping them around if they are not in the correct order. Then it moves to the next pair of values and continues until the end. When the end is reached it starts again from the beginning. If no swaps occur between first and last index, the array has been sorted. This is a very slow way to sort, but very easy to implement.

Here is the algorithm again, step by step:
1. Set up a counter for swaps and init it to 0
2. Set index to 1
3. Compare value in index to value in index+1
4. If value in index is larger, swap them and increase swap counter by one.
5. Set index to index+1
6. If index is equal to the size of array check the swap count.
7. If swap count is larger than 0, go back to step 1.
8. If swap count is 0, stop.

The example implementation below uses a for loop until the second last index and a **goto** to start again. There are multiple ways to implement any algorithm. Always test your implementation!
```lua
function swap(Array,s1,s2)
    local t=Array[s1]
    Array[s1]=Array[s2]
    Array[s2]=t
end

function bubble_sort(Array)
	::start::
	local swap_count=0
	for i=1,#Array-1 do
		if Array[i]>Array[i+1] then
			swap(Array,i,i+1)
			swap_count=swap_count+1
		end
	end
	if swap_count>0 then
		goto start
	end
end
-- Testing the sort
Cards={}
function TIC()
	for i=1,12 do
		Cards[i]=math.random(80)
	end
	for i=1,#cards do
		trace(Cards[i],4)
	end
	trace("---",5)
	bubble_sort(Cards)
	for i=1,#Cardsdo
		trace(Cards[i],4)
	end
	exit()
end
```
### Exercise
* Add sorting to the previous exercise and sort the cards after dealing them out.
* Can you come up with a better sorting algorithm?

## Grids
For card game purposes, a fixed sized grid is very useful to place cards into. To create a 5 by 5 grid, you need to have an array with 5x5 values. The size of an array to represent a grid of *width* by *height* is always *width* * *height*.

In a 5 by 5 grid, the first 5 values represent the columns on the first row. Values 6-10 represent the second row and so on. To draw such a grid on the screen using rectangles, you need to keep track of both column and row. To keep track of them both it is best to have two for loops, one inside the other.

The example code draws our grid on the screen.
```lua
function TIC()
	local SIZE=10
	local width=5
	local height=5
	for row=1,height do
		for column=1,width do
			local x=column*SIZE
			local y=row*SIZE
			rectb(x,y,SIZE,SIZE,4)
		end
	end
end
```
Every square in the grid has an unique index. This index is determined the same way that the card number was earlier. But instead of values and suits, here we have columns and rows. The math, however, is exactly the same.

To get the index of the square that is on the 3rd column on the first row, we simply take the column value: 3. This is because the first row is considered the zero row. And thus the index is equal to column + width * row -> index = 3 + 5 * 0.

To say it in another way, you can think of the index starting from 1. On the first row we have traversed zero full rows, so we multiply the row width with 0.
On the second row (row index 1), we have traversed one full row in addition to the current column. So the width is multiplied with 1.

In any case: the function to get the index of a square in the array (with rows and columns starting from 1) is:
```lua
index = column + width * (row-1)
```

### Exercises
* Draw the index number of each square on the grid.
* Declare a variable target and set it to a number. Draw the square with a matching index with a different color.
* Write a function that returns the row and colum of a given index. To return multiple values, simply separate them by comma. When saving the results, separate variables with comma, like we did with the mouse() function. Here is an example that returns two values:
```lua
function base_squared(x)
	return x, x*x
end
base, square = base_squared(2)
```

## Grid button input
Many games with a top down perspective use a grid to control the movement of the player and enemies. Each game object is assigned a square index and they are drawn on the grid using that index. Also checking for collisions becomes simple: the game just needs to check if the indices are equal.
To move around in a grid, we need to convert a direction key press to a change in the player's index. We also need to prevent the player from going outside the grid.

Here again the logic is the same that was used in selecting the value and suit of a card using the arrow keys. Left and right change the column, up and down change the row. If checks are used to prevent invalid values: those that would place the player outside the grid.

### Exercises
* Add button input to change the value of the target variable created in previous exercises.
* Prevent the target value becoming invalid.

## Grid mouse input
To easily select a square from the grid using a mouse, we need to figure out the square the mouse pointer is in. The simple solution would be to just test each square against the mouse position. This would work for our 5x5 grid, since the difference between the best case where the mouse is inside the first square, and the worst case where it is outside the grid, is just 24 checks. But for a 100x100 grid it is already 10 000 checks, which will start to slow things down even on a modern computer (also the TIC-80 is very slow) since these checks are usually made each frame. 

We need to find a way to know the target square in constant time. That means that we get the result in the same time regardless of how big the grid is and where the mouse is. The idea is to calculate the difference between the cursor position and the upper left corner of the grid. From this difference we can calculate how far inside the grid the cursor is both in terms of rows and columns. Then we use the obtained row and column values to calculate the index.

The algorithm is:
1. Check if mouse is inside or outside the grid. Use the size of the grid in the *point inside a rectangle* check.
2. If the mouse is inside the grid, subtract the upper left position of the grid from the cursor position. The cursor value is now in *grid coordinates*. This is similar to what was done with grapping the wool shirt in the wool shirt game.
3. Divide the cursor x and y values with the size of a square and store the results. The results tell us how far in the grid the cursor is.
4. The results are fractional numbers (numbers with decimals). To get the row and column, round them down using `math.floor()` function.
5. Use the rounded down values to calculate the index of the square where the mouse is.

### Exercises
* Implement the algorithm for mouse input.
* Change the target square when user clicks on a square.
* Add another variable hovered, which is used to store the index of the square the mouse is hovering over currently.

## Simple UI buttons
Using the mouse and button states we learned in Level 1, we can implement simple buttons and other areas (such as grid cells) that player can click on the mouse. The idea here is to make sure that the click happens inside the given area: the mouse button is pressed and released over the same button. By having a global mouse state, we can make a function `button(x,y,w,h,text,color)` that returns true if mouse was clicked on the given area. We can then use this function inside an if check to make changes in our game.

This example code draws a button that changes the background color:
```lua
-- Global mouse state
mouse_x=0
mouse_y=0
mouse_left=false
mouse_down_x=0
mouse_down_y=0
mouse_down=false
mouse_click=false

function read_mouse()
	local b,c,d
	mouse_click=false
	mouse_x,mouse_y,mouse_left,b,c,d=mouse()
	if mouse_left~= mouse_down then
		mouse_click=mouse_down
		if mouse_left then
			mouse_down_x=mouse_x
			mouse_down_y=mouse_y
		end
	end
	mouse_down=mouse_left
end

function point_in_rect(x,y,rx,ry,rw,rh)
	return x>=rx and x<rx+rw
	and y>=ry and y<ry+rh
end

function button(x,y,w,h,text,color)
	rect(x,y,w,h,color)
	print(text,x+2,y+2,12)
	
	if mouse_click then
		local pressed=point_in_rect(
			mouse_down_x,mouse_down_y,
			x,y,w,h)
		local released=point_in_rect(
			mouse_x,mouse_y,
			x,y,w,h)
		if pressed and released then
			return true
		end
	end
	
	return false
end

bg_color=13

function TIC()
	read_mouse()
	cls(bg_color)
	
	local clicked=button(100,100,40,10,"Change",4)
	if clicked then
		bg_color=10+(bg_color+1)%4
	end
	
	rect(mouse_x,mouse_y,4,4,3)	
end
```
### Exercises
* Try having an array of buttons and navigating between them using the arrow keys. Highlight the selected button.
* The `print()` returns the width of the printed text. Use this information to automatically set the width of the button so that the text always fits.

## Array of arrays
Since the grid is rectangular, that is every row has the same width, it is easy to store in an array. But for some situations the best solution is to store arrays in an array. For example in multiplayer card games each player's hand is an array. To facilitate any number of players, it is handy to store all the hands in one array. This way each player can have a different amount of cards in their hand and we can iterate through all the players easily and refer to a player using an array index.

The example code shows a simple card game where each player is dealt 5 cards and the player with most points wins. It uses many of the array functions created earlier.
```lua
PLAYER_AMOUNT=4
HAND_SIZE=5
Players={}
Deck={}

-- Array functions
function swap(Array,s1,s2)
    local t=Array[s1]
    Array[s1]=Array[s2]
    Array[s2]=t
end

function move(Source, Destination, value)
	if contains(Source,value) then
		remove(Source,value)
		add(Destination,value)
	end
end

function add(Array, value)
	Array[#Array+1]=value
end

function contains(Array, value)
	for i=1,#Array do
		if Array[i]==value then
			return true
		end
	end
	return false
end

function remove(Array, index)
	swap(Array, index, #Array)
	Array[#Array]=nil
end

function sum(Array)
	local result=0
	for i=1,#Array do
		result=result+Array[i]
	end
	return result
end

-- Game functions
function shuffle()
	for i=1,200 do
		local s1=math.random(#Deck)
		local s2=math.random(#Deck)
		swap(Deck,s1,s2)
	end
end

function init()
	for i=1,52 do
		Deck[i]=i
	end
	shuffle()
	for p=1,PLAYER_AMOUNT do
		Players[p]={}
	end
end

function deal()
	for i=1,HAND_SIZE do
		for p=1,#Players do
			move(Deck,Players[p],#Deck)
		end
	end	
end

winner=0
function TIC()
	cls(0)
	if btnp(0) then
		init()
		deal()
		winner=0
	end

	local highest=0
	for p=1,#Players do
		local score=sum(Players[p])
		print("Player "..p.." score is "..score,10,10*p)
		if score>highest then
			highest=score
			winner=p
		end
	end
	print("Player "..winner.." wins!",10,10+10*PLAYER_AMOUNT,5)
end
```
The main point is in the init() where the player hands are created by setting each value of the Players array to be an empty array: `Players[i] = {}` These arrays are then accessed by indexing. If you would need to get the second card of the third player you would write: `card = Players[3][2]`

### Exercises
* Print or draw the hands of players
* Change the logic of the game so that with each press of a button only one card is dealt to each player. The scores update with each press and the winner is shown when all players have been dealt 5 cards.
* Divide the game into turns. On their turn each player can either draw or fold. If they fold, they are no longer dealt any cards and cannot win even if they have the highest score in the end.

## One more card trick
We are almost ready to make all kinds of card games. We know how to init a deck, deal the cards and handle any amount of players. The last thing we need is to keep track which way the cards are facing. A card can be either visible or hidden: we see either the value or the back side. The trick is that we don't need extra variables to store the state of a card. As we are using values 1 to 52 to identify the cards and the value of 0 means *no card*, we can flip a card simply by multiplying the card number by -1. This preserves the absolute value of the card which identifies it. To flip it back again, we multiply again by -1, since multiplying two negative numbers produces a positive one.

The logic is that when drawing cards with the `draw_card(card_number,x,y)` function, we have three different cases:
* If the card number is 1 or greater, calculate suit and value and draw the card.
* If the card number is 0, don't draw anything.
* If the card number is negative, draw a backside.

```lua
function draw_card(card_number,x,y)
	if card_number>0 then
		local suit=get_suit(card_number)
		local value=get_value(card_number)
		draw_card_vs(value,suit,x,y)
	elseif card_number<0 then
		draw_card_back(x,y)
	end
end
```
### Exercise
* Modify your card drawing code to support flipped cards.
* Come up with a nice design for the back of card. Use sprites or drawing functions.

## Simple timer and animation
Measuring time is handled in level 3, but for the next game project you will likely need a simple timer to show the player messages and to stop input for a little while so that player has time to see what happens when they click on the cards.

This timer is also useful for actions that take a long press instead of a click. For example a confirmation button could use this mechanic.

To make a simple timer, we just need a constant time expressed in frames and a timer variable that counts down from that value. When we want to start the timer, we set the variable to the constant value. Then if the timer has value greater than zero, we decrease it by and show a message and/or pause the game. When timer reaches zero we continue the game.

The example code adds a timer to the button example shown earlier. When player has changed the color, a timer starts during which they need to press the confirm button. If the button is pressed, the color change stays in effect. Otherwise it is reverted. We also draw a bar that gets smaller as timer counts down.

```lua
-- Mouse state 
-- and
-- button() function here

bg_color=13
prev_color=bg_color

-- 2 seconds to confirm
CONFIRM_TIME=60*2
timer=0
SCR_W=240

function TIC()
	read_mouse()
	cls(bg_color)
	
	-- Choose what to draw 
	-- based on the timer
	if timer==0 then		
		local clicked=button(100,100,40,10,"Change",4)
		if clicked then
			-- Start the timer
			timer=CONFIRM_TIME
			-- Save current color
			prev_color=bg_color
			bg_color=10+(bg_color+1)%4
		end
	else
		timer=timer-1
		if timer==0 then
			bg_color=prev_color
		end
		
		-- Time indicator bar on top
		local time_left=timer/CONFIRM_TIME
		rect(0,0,SCR_W,10,1)
		rect(0,0,SCR_W*time_left,10,4)
		print("Are you sure?",SCR_W/2,2,12)
		
		local confirm=button(100,100,50,10,"Confirm",4)
		if confirm then
			timer=0
		end
	end
		
	rect(mouse_x,mouse_y,4,4,3)	
end
```


## End of level 2
You are now ready to make the next game, which is the [memory game](Game_memory)

