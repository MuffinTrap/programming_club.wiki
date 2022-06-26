A simple version on the arcade classic. A mole appears randomly on the screen and the player has to click on it to score a point. This version is simple in that the mole waits until clicked.

## Features
* Player moves a hammer with using the mouse
* Mole appears at random location on the screen
* If player clicks on the mole, they get a point

## Implementing the features
* Track the mouse position and state of left mouse button
* Notice when the mouse button is pressed and released.
* When the mouse is pressed, record the mouse coordinates
* When the mouse is released, record the coordinates again to different variables
* Check if mouse coordinates are inside the mole hit rectangle
* If they are, add a point and randomize the position of more rectangle

## Example implementation
This implementation has a hammer sprite at indices #1 and #2, and a 2x2 sprite mole in #3
```lua
-- title:  Whack-a-mole
-- author: muffintrap
-- desc:   Whack a mole
-- script: lua
SCR_W=240
SCR_H=136
BG_COLOR=7

mole_x=0
mole_y=0
mole_sz=16

score=0

mouse_x=0
mouse_y=0
mouse_down_x=0
mouse_down_y=0
mouse_left=0
mouse_down=false
mouse_click=false

function read_mouse()
	local b,c,d
	mouse_x,mouse_y,mouse_left,b,c,d=mouse()
	mouse_click=false
	
	if mouse_left~=mouse_down then
		mouse_click=mouse_down
		if mouse_left then
			mouse_down_x=mouse_x
			mouse_down_y=mouse_y
		end
	end
	mouse_down=mouse_left
end

function mbtnp()
	return mouse_click
end

function point_in_rect(x,y,rx,ry,rw,rh)
	return x>rx and x<=rx+rw
	and y>ry and y<=ry+rh
end

function click_on_mole()
	if mbtnp() then
		local down=point_in_rect(
			mouse_down_x,mouse_down_y,
			mole_x,mole_y,mole_sz,mole_sz)
		local up=point_in_rect(
			mouse_x,mouse_y,
			mole_x,mole_y,mole_sz,mole_sz)
		return down and up
	end
	return false
end

function draw_mole(x,y)
	spr(3,x,y,
		BG_COLOR,1,0,0,2,2)
end

function draw_hammer(x,y)
	spr(1,x,y,
	BG_COLOR,1,0,0,2,1)
end

function random_mole()
		mole_x=math.random(0,SCR_W-mole_sz)
		mole_y=math.random(0,SCR_H-mole_sz)
end

-- randomize the first position
random_mole()

function TIC()
	cls(BG_COLOR)
	
	read_mouse()
	if click_on_mole() then
		random_mole()
		score=score+1
	end
	
	draw_mole(mole_x,mole_y)
	draw_hammer(mouse_x,mouse_y)
	print(score,10,10,5)
end
```