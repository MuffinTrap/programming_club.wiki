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
