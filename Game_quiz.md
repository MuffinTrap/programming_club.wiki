This level 2 game uses arrays to store several multiple choice questions. The order of questions and the order of answers are randomized. After all questions a score is displayed.

## List of features
* An array of arrays containing the questions and choices
* Randomizing the order of answers before displaying the question.
* Selecting an answer with arrow keys and submitting with a button press.
* Keeping score of correct answers.
* Showing an end screen after all the questions and displaying the score.

## Implementing the features
* Create a Questions array containing Question arrays.
* Each Question array has the question as the first element, correct answer as the second and incorrect answers for the rest of the array.
* Create a question_index variable to store the index of active question.
* Randomize a new position for the correct answer and store it.
* Swap the correct answer with the answer in the randomized position.
* Display the question and choices
* Listen to Up and Down arrow keys to select an answer. Highlight the selected one with color or an arrow
* Listen to button (A) press. (Z on the keyboard, button index 4)
* When (A) is pressed, compare the index of the answer to the stored index of the correct answer.
* If the indices match, increase the score.
* Increase the value of question_index. If there are questions left, randomize the position of correct answer again.
* When value of question_index exceeds the size of Questions array, show the score.

## Example implementation
```lua
-- title:  Quiz
-- author: muffintrap
-- desc:   Trivia quiz game
-- script: lua

Questions={
	{
	"What is the cutest animal?",
	"Bunny",
	"Tree",
	"Teapot",
	},
	{
	"How many months are in a year?",
	"12",
	"6",
	"None",
	},
}

UP=0
DOWN=1
BTN_A=4
-- 1:Question, 2:Correct answer
ANS=2
	
q_index=0
answer=0
choice=0
score=0

function swap(Array,s1,s2)
	local temp=Array[s1]
	Array[s1]=Array[s2]
	Array[s2]=temp
end

function next_question()
	q_index=q_index+1
	if q_index<=#Questions then
		local Current=Questions[q_index]
		-- Randomize a new position for
		-- the correct answer and store it
		local rand=math.random(ANS,#Current)
		swap(Current,ANS,rand)
		answer=rand
	end
end

function run_question(x,y)
	if btnp(UP) then 
		choice=choice-1 
	end
	if btnp(DOWN) then 
		choice=choice+1
	end
	-- Limit to available
	local Current=Questions[q_index]
	local max=#Current
	if choice<ANS then
		choice=ANS
	end
	if choice>max then
		choice=max
	end
	
	print(Current[1],x,y,4)
	for i=ANS,max do
		local color=8
		if choice==i then
			color=5
		end
		print(Current[i],x,y+i*10,color)
	end
	print("Press Z to answer",x,y+(max+2)*10,4)
	
	if btnp(BTN_A) then
		if choice==answer then
			score=score+1
		end
		next_question()
	end	
end

function run_score(x,y)
	print("You scored "
	..score.."/"..#Questions..
	" points.",x,y,5)
end

function init()
	q_index=0
	score=0
	answer=0
	next_question()
end

-- This is run before game starts
init()

function TIC()
	cls(0)
	-- Debug
	print("Q "..q_index.."/"..#Questions,0,0)
	print("S "..score.."/"..#Questions,0,10)
	print("C "..choice,0,20)
	print("A "..answer,0,30)
	--

	local px=40
	local py=20
	
	local ask=(q_index<=#Questions)
	
	if ask then
		run_question(px,py)
	else
		run_score(px,py)
	end
end
```