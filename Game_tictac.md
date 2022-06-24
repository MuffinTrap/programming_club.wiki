This game features a grid and mouse input to it. Alternatively, you can impelement keyboard input.

Note how the indices of array start from 1 by default, but the grid position calculations expect the top left cell to be number 0. Watch out for off-by-one errors.

The difficult part is the win check, where you need to move from one cell to adjacent cell and count the symbols. Although the game is simple, all different situations must work correctly. The example implementation uses automated testing to verify that a win is always detected correctly.

## Features
* A 3x3 grid
* Clicking on an empty cell places either X or O and changes the active symbol
* When a symbol has been placed, check if game has been won
* Game is won when:
* 3 same symbols are found on a row, column or either diagonal
* Don't allow adding more symbols after game has been won.

## Implementing the features
* Init a grid
* Draw the grid and the cell numbers on them
* Draw the mouse cursor
* Keep track of mouse state and clicks (or what cell is selected by keyboard)
* Notice when the mouse is clicked inside a cell: that is, the mouse button is pressed and released inside the same grid square
* Keep track of active symbol.
* On a click, try to place a symbol on the clicked cell. Only allow placing if cell is empty
* After placing a symbol, check if that symbol creates a row/column/diagonal of 3 identical symbols.
* If it does, prevent further symbols
* Draw an indication of victory: a text, an end screen, a line over the 3 symbols?
* Optional, but recommended: write a function that tests all the winning conditions.

## Example implementation
```lua
-- title:  TIC TAC TOE
-- author: muffintrap
-- desc:   tic em toes
-- script: lua

DEBUG=false

SCR_W=240
SCR_H=136

-- These could just be one
-- variable :)
WIDTH=3
HEIGHT=3
SCORE=3

SIZE=32

-- Directions for win
DIR_NONE="No win"
DIR_RIGHT="Right"
DIR_DOWN="Down"
DIR_LEFT="Left"
DIR_DOWN_RIGHT="Diag.R"
DIR_DOWN_LEFT="Diag.L"

EMPTY="-"
X="X"
O="O"

-- Colors
C_GRID=5
C_X=3
C_O=11

--mouse state
mouse_x=0
mouse_y=0
mouse_down_x=0
mouse_down_y=0
mouse_left=false
mouse_down=false
mouse_click=false

Grid={}
active_symbol=X
last_victory=DIR_NONE
victory_start=-1

function read_mouse()
	local b,c,d
	mouse_x,mouse_y,mouse_left,b,c,d=mouse()
	mouse_click=false
	if mouse_left~=mouse_down then
		mouse_click=mouse_down
		if mouse_down then
			mouse_down_x=mouse_x
			mouse_down_y=mouse_y
		end
	end
	mouse_down=mouse_left
end

function point_in_rect(x,y,rx,ry,rw,rh)	
	return (x>=rx and x<rx+rw and
		y>=ry and y<ry+rh)
end

--[[ 
Returns the cell, first is 0
Return -1 if outside grid
]]--
function point_in_cell(gx,gy,x,y)
	local gw=WIDTH*SIZE
	local gh=HEIGHT*SIZE
	local in_grid=point_in_rect(x,y,gx,gy,gw,gh)
	local cell=-1
	if not in_grid then
		return cell
	end
	local in_x=x-gx
	local in_y=y-gy
	local col=in_x//SIZE
	local row=in_y//SIZE
	return math.floor(col+row*WIDTH)
end

--[[ 
To avoid off by one errors 
elsewhere, always use these functions
to access the grid
]]--
function set_symbol(cell,symbol)
	local index=cell+1
	if index>0
	and Grid[index]==EMPTY then
		Grid[index]=symbol
		return true
	end
	return false
end

function get_symbol(cell)
	local index=cell+1
	return Grid[index]
end

-- Grid/Cell functions
function get_row(cell)
	return cell//WIDTH
end

function get_col(cell)
	return cell%WIDTH
end

function get_cell(column,row)
	return column+row*WIDTH
end

--[[ 
Note how this function calls itself
to get the diagonals
]]--
function cell_in_dir(start,dir,steps)
	if dir==DIR_RIGHT then
		return start+steps
	elseif dir==DIR_LEFT then
		return start-steps
	elseif dir==DIR_DOWN then
		return start+WIDTH*steps
	elseif dir==DIR_DOWN_RIGHT then
		local down=cell_in_dir(start,DIR_DOWN,steps)
		return cell_in_dir(down,DIR_RIGHT,steps)
	elseif dir==DIR_DOWN_LEFT then
		local down=cell_in_dir(start,DIR_DOWN,steps)
		return cell_in_dir(down,DIR_LEFT,steps)
	elseif dir==DIR_NONE then
		return start
	end
end

--[[
For cell and direction, this function
returns the starting cell on leftmost
column, top row, or either top corner
]]--
function get_win_start(cell,dir)
	local row=get_row(cell)
	local col=get_col(cell)
	
	if dir==DIR_RIGHT then
		return get_cell(0,row)
	elseif dir==DIR_DOWN then
		return get_cell(col,0)
	elseif dir==DIR_DOWN_RIGHT then
		return 0
	elseif dir==DIR_DOWN_LEFT then
		return WIDTH-1
	else
		return cell
	end
end

function get_cell_xy(gx,gy,cell)
	local c=get_col(cell)
	local r=get_row(cell)
	local cx=gx+c*SIZE
	local cy=gy+r*SIZE
	return cx,cy
end

--[[
Zero based indexing to avoid 
off by one errors
]]--
function draw_grid(x,y)
	for col=0,WIDTH-1 do
		for row=0,HEIGHT-1 do
			local cell=get_cell(col,row)
			
			local rx,ry=get_cell_xy(x,y,cell)
			local symbol=get_symbol(cell)
			
			rectb(rx,ry,SIZE,SIZE,C_GRID)
			draw_symbol(symbol,rx,ry)
			if DEBUG then
				print(cell,rx+2,ry+2,C_GRID)
			end
		end
	end
end

function draw_symbol(symbol,x,y)
	local x=x+SIZE/2-8
	local y=y+SIZE/2-8
	local color=C_X
	if symbol==O then
		color=C_O
	end
	if symbol~=EMPTY then
		print(symbol,x,y,color,true,4)
	end
end

--[[
Draws a line over the cells which
form the winning line
]]--
function draw_victory(gx,gy,dir,start)
	print("WINNER!",gx,gy-10,4)
	
	local end_cell=cell_in_dir(start,dir,2)
	
	local sx,sy=get_cell_xy(gx,gy,start)
	local ex,ey=get_cell_xy(gx,gy,end_cell)
	
	-- calculate middle of cell
	local hs=SIZE/2
	local sx=sx+hs
	local sy=sy+hs
	local ex=ex+hs
	local ey=ey+hs
	-- thick line
	for x=-1,1 do
		for y=-1,1 do
			line(sx+x,sy+y,ex+x,ey+y,12)
		end
	end
end

function draw_mouse(x,y)
	spr(1,x,y,5)
end

--[[
start is a cell number
Returns true if finds same symbol
other than EMPTY
SCORE times
]]--
function check_same(start,dir)
	local symbol=get_symbol(start)
	if symbol==EMPTY then
		return false
	end
	
	local count=0
	for i=0,SCORE-1 do
		local cell=cell_in_dir(start,dir,i)
		if get_symbol(cell)==symbol then
			count=count+1
		end
	end
	return count==SCORE
end

--[[
Check if given cell forms
a win on row or column
Always checks diagonals too
In case of win, returns direction
and starting cell.
Otherwise returns DIR_NONE,-1
]]--
function check_win(cell)
	local Directions={DIR_RIGHT,
		DIR_DOWN,
		DIR_DOWN_RIGHT,
		DIR_DOWN_LEFT}
	
	for i=1,#Directions do
		local direction=Directions[i]
		local start=get_win_start(cell,direction)
		if check_same(start,direction) then
			return direction,start
		end
	end

	return DIR_NONE,-1
end

--[[
Returns win direction and start cell
]]--
function input(gx,gy,symbol)
	if mouse_click then
		local cell=point_in_cell(gx,gy,mouse_x,mouse_y)
		local d_cell=point_in_cell(gx,gy,mouse_down_x,mouse_down_y)
		if cell==d_cell then
			local move_made=set_symbol(cell,symbol)
			if move_made then
				next_player()
				return check_win(cell)
			end
		end
	end
	return DIR_NONE,-1
end

function next_player()
	local	next=O
	if active_symbol==O then
		next=X
	end
	active_symbol=next	
end

--[[ 
Fills the grid with X
and test all victories on
every point
]]--
function run_tests()
	for i=1,#Grid do
		Grid[i]=X
	end
		
	local Directions={DIR_RIGHT,
		DIR_DOWN,
		DIR_DOWN_RIGHT,
		DIR_DOWN_LEFT}
	
	local ok_count=0
	for d=1,#Directions do
		local dir=Directions[d]
		for i=0,#Grid-1 do
			local start=get_win_start(i,dir)
			local ok=check_same(start,dir)
			if ok then
				ok_count=ok_count+1
			else
				trace(dir.." @ "..i.." FAILED",1+d)
			end
		end
	end
	
	return ok_count==#Directions*#Grid
end

function init()
	for i=1,WIDTH*HEIGHT do
		Grid[i]=EMPTY
	end
	active_symbol=X
	last_victory=DIR_NONE
	victory_start=-1
end

-- Game code starts
init()
if run_tests()then
	init
else
	exit()
end
	
function TIC()
	read_mouse()

	cls(0)
	
	if DEBUG then
		print(active_symbol,10,20,4)
		print(last_victory,10,30,5)
	end
	
	local gx=SCR_W/2-WIDTH*SIZE/2
	local gy=SCR_H/2-HEIGHT*SIZE/2
	draw_grid(gx,gy)
	
	-- Input only when game is running
	if last_victory==DIR_NONE then
		last_victory,victory_start=input(gx,gy,active_symbol)
	else
		draw_victory(gx,gy,last_victory,victory_start)
	end
	
	draw_mouse(mouse_x,mouse_y)
end
```