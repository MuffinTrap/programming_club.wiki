# Level 1

## Variables
Syntax of variable declaration is `variable_name = value` or `variable_name = other_variable`
Value can be a number, boolean, string of characters or Object.
If other variable is given as a value, the value of that variable is copied.

Variables can be declared anywhere. Preceding the variable name with keyword **local** creates a local variable that is only accessible until the next **end**. Variables that are not local, are global variables and are accessible everywhere. It is a good practice to use local variables whenever possible.

The example code declares different variables and writes their values to the TIC-80 command line by using the trace() function. This function is useful for testing your code and seeing the results of operations. At the very end there is call to exit() which will change from graphical mode back to the command line. Since we are not drawing any graphics yet you need to remember to place this in the end or press **ESC** to see the output of trace().

Lines starting with -- are comments and are ignored when the code is run.

``` lua
-- Numbers
integer=20
negative=-5
fraction=1.99

function TIC()
	trace(integer)
	-- Operator .. concatenates values to text
	trace("Value of negative is: " .. negative)
	-- Numbers support the basic math operations + - * and /
	trace(2+2)
	trace(1-3)
	trace(5*2)
	trace(10/3)
	local product=integer*negative
	trace("Product is " .. product)
	-- For integer division use //
	trace(10//3)
	-- For getting the remainder of integer division, use % aka modulo
	trace(10%3)
	exit()
end
```

### Exercise
Write your own program that translates days to seconds and seconds to days. Use variables to store the multipliers and dividers and present the calculation using variables. Don't account for leap yeas :)

``` lua
function TIC()
	local input_days=1
	local input_seconds=5000
	local out_seconds = 0
	local out_days = 0

	-- Your code here

	trace("Days to seconds: " .. input_days .. " days is " .. out_seconds .. " seconds")
	trace("Seconds to days: " .. input_seconds .. " seconds is " .. out_days .. " days")
	exit()
end
```

## Calling functions
TIC-80 comes with a selection of functions that can be used to draw things, read input, measure time etc. Functions require zero or more parameters to specify what the function should do. Some parameters are optional, meaning that if they are not provided, a default is used. Documentation of the functions is found in the TIC-80 website. The documentation gives the function name and the list of parameters. Optional parameters and their default values are surrounded with brackets.
For example the documentation for screen clearing function `cls [color=0]` means that the cls() function takes one optional parameter. If the parameter is not given, it gets the default value 0.

The `function TIC()` is special because it is called every frame or every 16 milliseconds or 60 times per second. To draw things on the screen, call the cls() function at the start of the TIC() to clear the screen of the previous frame.

This code first clears the screen to dark blue and then draws different shapes over it. To see what color is what, press **F2** to change to sprite editor and mouse over the colors in the palette. [The screen size of TIC-80](https://github.com/nesbox/TIC-80/wiki/display) is 240 by 136 pixels.

The example code calls different drawing functions. Change the numbers around and read the [documentation](https://github.com/nesbox/TIC-80/wiki/API#drawing) for each one to become familiar with them.
``` lua
function TIC()
	cls(9)
	rect(70,30,60,40,4)
	elli(180,30,16,40,2)
	circ(100,100,10,6)
	tri(4,130, 80,80, 20,40, 11)
end
```
### Exercise
Using the drawing functions, draw your favourite flag. See the [gallery at Wikipedia](https://en.wikipedia.org/wiki/Gallery_of_sovereign_state_flags) for inspiration

