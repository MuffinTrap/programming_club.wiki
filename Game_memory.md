# Memory game
This game project should be done after completing level 2. Note that this game is much much more complex than wool shirt game. Take your time and make sure one thing works perfectly before moving on to next one. Simplify the requirements if you want to.

## List of features
* Cards are drawn on a grid (a grid rectangle can be larger than a card)
* Pairs and their positions are randomized
* Players take turns to click on the cards using the mouse
* When cards are clicked, they flip over.
* Discovered pairs are removed and given to the finding player
* After the grid is clear, the winning player is announced.

## List of graphics
* Cards: symbols, numbers and backside. Or you can just use simple symbols like circle, square and triangle etc.
* Mouse cursor (can be different for each player)

## Implementing the features
1. Init the game:
* Initialize a deck of cards.
* Initialize a grid.
* Draw a debug grid.
* Add mouse input to the grid and test it.
* Initialize multiple players. Add a hand array for each player. (Note, just start with one)
* Based on how many different symbols you have, adjust the deck and grid to be double that amount to get a pair of each symbol.
* Create a deck containing two of each symbol.
* Shuffle the deck of pairs.
* Deal from the deck to the grid.
2. Implement the game loop:
* Draw the cards on the grid.
* Add collision detection between cursor and a card. (Or simplify by just checking the mouse against the grid cell)
* Add flipping the cards over with mouse button.
* Keep track of the flipped cards, A and B.
* When A and B are the same card number, copy them to the player's hand and replace them in the pair deck with zeros.
* Optional: Draw the hand or score of each player on the borders of the screen.
* Keep track of active player and change it when A and B are not the same number.
* When all pairs are found, or when the deck of pairs is all zeroes, the game ends.
3. Draw an end screen:
* Show the pairs found by each player.
* Show the winning player.

4. Extras
* Add buttons to change the number of players before the game starts.
* Add a button start the game. This can also be shown on the end screen to return back to player amount selection.

## Make sure players know what is going on.
* Assing each player a color.
* Use this color in drawing the player cursor, in drawing their score and draw a border around the card the cursor is hovering over.

## Example implementation
This example has 8 16x16 sprites on the top row of the spritesheet for the symbols and four cursor images starting on sprite #32.
Also there is a starting menu and an end screen. Your game does not have to be this complicated.

```lua
-- title:  Memory game
-- author: muffintrap
-- desc:   find matching pairs
-- script: lua

-- Constants
DEBUG=false
SCR_W=240
SCR_H=136
CARD_W=20
CARD_H=22
CELL_SIZE=24
SYMBOL_AMOUNT=8
SYMBOL_SIZE=16
-- Since we have 8 symbols
-- we only want 16 cards
WIDTH=4
HEIGHT=4

SHOW_TIME=60 --in frames

-- Colors
BLACK=0
WHITE=12
CARD=WHITE
BACK=9
BOARD=7
PLAYER_COLORS={2,3,4,11}

-- Game states
STATE_MENU=0
STATE_WAIT=1
STATE_PLAY=2
STATE_END=3
-- Input
MATCH=0
NEXT_PLAYER=1
CONTINUE=2

-- Globals
-- input variables
mouse_x=0
mouse_y=0
mouse_down_x=0
mouse_down_y=0
mouse_left=false
mouse_click=false
mouse_down=false

-- Cards, Hands and visible cards
Grid={}
Players={}
Visible={}

-- Initial game state
game_state=STATE_MENU
player_count=0
last_result=CONTINUE
show_timer=0
active_player=1

-- Array functions
function move(Source,Destination,value)
	for i=1,#Source do
		if Source[i]==value then
			Source[i]=0
			Destination[#Destination+1]=value
			return true
		end
	end
	return false
end

function add(Array,value)
	Array[#Array+1]=value
end

function flip(Array,value)
	for i=1,#Array do
		if Array[i]==value then
			Array[i]=value*-1
			break
		end
	end
end

function init(player_amount)
	-- Always clear all hands,
	-- otherwise rematch with a
	-- different amount could
	-- be won by someone from last
	-- game
	for i=1,4 do
		Players[i]={}
	end
	player_count=player_amount
	active_player=1
	
	-- Clear grid
	for i=1,WIDTH*HEIGHT do
		Grid[i]=0
	end
	--Create cards
	local Cards={}
	for i=1,SYMBOL_AMOUNT do
		Cards[i]=i
	end
	--Duplicate
	local card_amount=#Cards
	for i=1,card_amount do
		Cards[card_amount+i]=Cards[i]
	end
	--Shuffle
	for i=1,100 do
		local r1=math.random(#Cards)
		local r2=math.random(#Cards)
		local t=Cards[r1]
		Cards[r1]=Cards[r2]
		Cards[r2]=t
	end
	--Deal them to grid and flip
	for i=1,#Cards do
		Grid[i]=Cards[i]*-1
	end
end

function count_hidden()
	local count=0
	for i=1,#Grid do
		if Grid[i]~=0 then
			count=count+1
		end
	end
	return count
end

function row(i)
	return (i-1)//WIDTH
end
function col(i)
	return (i-1)%WIDTH
end

function get_card_coords(cx,cy)
	local card_x=cx+CELL_SIZE/2-CARD_W/2
	local card_y=cy+CELL_SIZE/2-CARD_H/2
	return card_x,card_y
end

function draw_card_bg(x,y,fill,border)
	rect(x,y,CARD_W,CARD_H,fill)
	rectb(x,y,CARD_W,CARD_H,border)
end

function draw_card(x,y,symbol)
	local sz=SYMBOL_SIZE
	if symbol>0 then
		local sx=x+CARD_W/2-sz/2
		local sy=y+CARD_H/2-sz/2
		draw_card_bg(x,y,CARD,BLACK)
		local sprite=(symbol-1)*2
		spr(sprite,sx,sy,15,1,0,0,2,2)		
	elseif symbol<0 then
		draw_card_bg(x,y,BACK,WHITE)
	end
end

function draw_hand(x,y,number,color,Player_hand)
	local cx=x
	print("Player "..number,x,y-10,color)
	for i=1,#Player_hand,2 do
		draw_card(cx,y,Player_hand[i])
		cx=cx+CARD_W/2
	end
end

function draw_all_hands(y,Hands)
	for p=1,player_count do		
			draw_hand(4+(p-1)*SCR_W/4,
				y,
				p,
				PLAYER_COLORS[p],
				Players[p])
		end
end

function draw_grid(x,y,Array)
	local sz=CELL_SIZE
	for i=1,#Array do
		local cx=x+col(i)*sz
		local cy=y+row(i)*sz
		if DEBUG then
			local color=15
			rectb(cx,cy,sz,sz,color)
		end
		-- Center the card
		local card_x,card_y=get_card_coords(cx,cy)
		draw_card(card_x,card_y,Array[i])
	end
end

function draw_cursor(x,y,player)
	spr(32+player-1,x,y,15)
end

function point_in_rect(x,y,rx,ry,rw,rh)
	if x>=rx and x<rx+rw
	and y>ry and y<ry+rh then
		return true
	else
		return false
	end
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

-- Check mouse pointer against
-- grid and the cards.
-- Returns cell,card
-- cell is -1 if outside grid
-- card is the card value
function get_cell_card(mx,my,gx,gy,Array)
	local cell=-1
	local card=0
	--is mouse over grid?
	local gw=WIDTH*CELL_SIZE
	local gh=HEIGHT*CELL_SIZE
	local inside=point_in_rect(mx,my,gx,gy,gw,gh)
	if not inside then
		return cell,card
	end

	local in_x=mx-gx
	local in_y=my-gy
	local col=in_x//CELL_SIZE
	local row=in_y//CELL_SIZE
	cell=col+row*WIDTH
	
	-- Is there a card
	local cx=gx+col*CELL_SIZE
	local cy=gy+row*CELL_SIZE
	local card_x,card_y=get_card_coords(cx,cy)
	local on_card=point_in_rect(mx,my,
		card_x,card_y,CARD_W,CARD_H)
	if on_card then
		card=Array[cell+1]
	end
		
	return cell,card
end

function read_mouse()
	mouse_x,mouse_y,mouse_left,c,d,e=mouse()
	mouse_click=false
	if mouse_left~=mouse_down then
		mouse_click=mouse_down
		-- Store where mouse went down
		if mouse_left then
			mouse_down_x=mouse_x
			mouse_down_y=mouse_y
		end
	end
	mouse_down=mouse_left
end

--[[ input()
When player clicks
	-Check if clicked a cell and a
	face down card
	-If so, store clicked card
	-If 2 cards are stored, check if
	they match
	-If they match, move them to hand
	and return MATCH
	-If they don't, return NEXT_PLAYER
	-In any other case, return continue
]]--

function input(gx,gy,Array,Player_hand)
	if not mouse_click then
		return CONTINUE
	end
	-- Mouse was clicked,
	-- check if went down and up on same card
	local down_cell,down_card=get_cell_card(
		mouse_down_x,mouse_down_y,gx,gy,Array)
	local up_cell,up_card=get_cell_card(
		mouse_x,mouse_y,gx,gy,Array)
		
	local same=(down_cell==up_cell 
	and down_card==up_card)

	if not same then
		return CONTINUE
	end
	
	local card=up_card*-1
	if card==0 then
		return CONTINUE
	end
	local cell=up_cell
	local index=cell+1
	Array[index]=card
	
	add(Visible,card)
	if #Visible==2 then
		if Visible[1]==Visible[2] then
			return MATCH
		else
			return NEXT_PLAYER
		end
	else
		return CONTINUE
	end
end



-- Game state functions
function run_menu()
	print("MEMORY GAME",40,20,12)
	print("How many players?",40,40,12)
	-- 4 buttons, change color of
	-- selected
	for i=1,4 do
		local color=8
		if i==player_count then
			color=9
		end
		if button(40,40+i*10,60,10,
		""..i.." Players",color) then
			player_count=i
		end
	end
	
	if player_count>0 then
		if button(40,100,50,10,"START",1) then
			game_state=STATE_PLAY
		end
	end
	
	draw_cursor(mouse_x,mouse_y,1)
end

function run_play()
	-- center the grid
	local gw=WIDTH*CELL_SIZE
	
	local grid_x=SCR_W/2-gw/2
	local grid_y=SCR_H/2-gw/2
	
	if game_state==STATE_PLAY then
		local result=input(grid_x,grid_y,Grid)
		if result==MATCH or result==NEXT_PLAYER then
			game_state=STATE_WAIT
			show_timer=SHOW_TIME
			last_result=result
		end
	elseif game_state==STATE_WAIT then
		if show_timer>0 then
			show_timer=show_timer-1
		else
			-- Act on last result
			if last_result==MATCH then
				-- Give cards to player
				for i=1,#Visible do
					move(Grid,Players[active_player],Visible[i])
				end
				-- Check if game is over
				if count_hidden()==0 then
					game_state=STATE_END
				else
					game_state=STATE_PLAY
				end
			elseif last_result==NEXT_PLAYER then
				-- Hide cards
				for i=1,#Visible do
					flip(Grid,Visible[i])
				end
				active_player=active_player+1
				if active_player>player_count then
					active_player=1
				end
				game_state=STATE_PLAY
			end
			-- Reset Visible
			Visible={}
			-- Reset result
			last_result=CONTINUE
		end
	end
	
	-- Draw game	
	local pcolor=PLAYER_COLORS[active_player]
	-- Waiting time
	if game_state==STATE_WAIT then
		local prog=show_timer/SHOW_TIME
		rect(0,0,SCR_W*prog,8,pcolor)
		local text_x=SCR_W/2-40
		local text_y=2
		if last_result==MATCH then
			print("MATCH!",text_x,text_y,12)
		elseif last_result==NEXT_PLAYER then
			print("NEXT PLAYER",text_x,text_y,12)
		end
	end
	
	print("Player "..active_player.." turn",
	20,10,pcolor)
	
	draw_grid(grid_x,grid_y,Grid,
		mouse_cell,mouse_card)

	draw_all_hands(SCR_H-CARD_H/2,Players)
		
	draw_cursor(mouse_x,mouse_y,active_player)
end

function run_end()
	local score=0
	local winner=1

	for p=1,player_count do
		local pscore=#Players[p]/2
		if pscore>score then
			score=pscore
			winner=p
		end
	end
		
	print("Player "..winner.." wins!",
		40,20,PLAYER_COLORS[winner])
			
	draw_all_hands(60,Players)	
		
	if button(40,100,80,10,"New Game",1) then
		game_state=STATE_MENU
	end
	draw_cursor(mouse_x,mouse_y,winner)
end

function TIC()
	read_mouse()

	cls(BOARD)
	
	if game_state==STATE_PLAY or
		game_state==STATE_WAIT then
		run_play()
	elseif game_state==STATE_END then
		run_end()
	elseif game_state==STATE_MENU then
		run_menu()
		if game_state==STATE_PLAY then
			init(player_count)
		end
	end
end
```
