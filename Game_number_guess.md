In this very simple game the player tries to guess a number, that has been randomly selected by the computer. On each guess the programm tells the player if their guess was too low or too high.

## List of features
* Randomize a secret number
* Change the guess with arrow keys
* Submit the guess with button
* Print the result and keep showing it until the next guess.

## Implementing the features
* Use function `math.random(N)` to randomize a number between 1 and N. Store this into a variable **correct**
* Init a variable **guess** that is initially set to zero.
* Print the correct number on the top left of the screen to verify that the program works.
* Print on the top of the screen: "Guess the correct number between 1 and N", where N is the biggest number you used in math.random()
* Check if player presses the Up and Down arrow keys. Change the value of **guess** on each press. Prevent the value becoming zero or larger than N.
* Check if player presses the (A) (Z on the keyboard, button index 4) button. When they do, compare the **guess** to **correct**
* Store the result of the guess to a variable **result**, use -1 if smaller, 0 if correct and 1 if bigger.
* Depending of the value in **result** print:
* If 0, print message "Correct"
* If -1, print message "Too small"
* If 1, print message "Too big"
* If **result** is 0 then pressing (A) again resets the game.

## Example implementation
```lua
-- title:  Guess the number
-- author: muffintrap
-- desc:   guess the secret number
-- script: lua

UP=0
DOWN=1
BTN_A=4
MAX=10

correct=0
guess=0
result=0

function init()
	correct=math.random(MAX)
	guess=0
	result=-2
end

-- init() is called once before
-- game starts
init()
function TIC()

	cls(0)
	
	-- Debug
	--print(correct,0,0)
	-- 
	local print_x=40
	
	print("Guess the number between 1 and "..MAX,print_x,40,4)
	print("Your guess: "..guess,print_x,50,5)
	print("Press Z to submit",print_x,60,4)

	local found=(result==0)
	
	if found then
		if btnp(BTN_A) then
			init()
		end
	else
		if btnp(UP) then guess=guess+1 end
		if btnp(DOWN) then guess=guess-1 end
		
		-- Limit guess to possible values
		if guess<1 then
			guess=1
		elseif guess>MAX then
			guess=MAX
		end
		
		if btnp(BTN_A) then
			if guess==correct then
				result=0
			elseif guess<correct then
				result=-1
			elseif guess>correct then
				result=1
			end
		end
	end

	local result_x=40
	local result_y=70
	
	if result==0 then
		print("Correct!",result_x,result_y,6)
		print("Press Z to play again",result_x,result_y+10,4)
	elseif result==-1 then
		print("Too small",result_x,result_y,3)
	elseif result==1 then
		print("Too large",result_x,result_y,3)
	end
	
end

```