# Sakarin villapaita peli (Sakari's Wool Shirt Game)
This game project utilizes everything from Level 1. It is a simple game with just one feature and two states.

In addition to programming, in this project you will also learn basics of game design and some graphics tips.

The idea of this game is simple. Sakari is feeling cold and player needs to help them by putting a warm woollen shirt on them.

When doing a game, you can break the process down to phases:

1. List the features of the game. What needs to be programmed?
2. List the graphics needed. What can be drawn with sprites and what is easier to draw with drawing functions?
3. Implement the features, use debug graphics to verify that everything works correctly.
4. Add the graphics (and remove the debug graphics)
5. Make sure player understands what to do.
6. Add _juice_ and decorations to make the game look and feel better.

## List of features.
* Sakari can feel cold or warm. Initially Sakari feels cold.
* Player can use the mouse.
* Cursor is drawn on the mouse position.
* Sakari is drawn.
* Shirt is drawn.
* If player presses mouse button down while cursor is on the shirt, the shirt starts to move with the mouse cursor.
* When player is dragging the shirt and releases the left mouse button, the shirt no longer moves with the mouse cursor.
* When player is dragging the shirt and the shirt is in correct position over Sakari, the shirt snaps into position.
* If player lets go of the left mouse button when shirt is snapping to position, Sakari is no longer cold.
* If shirt is removed by dragging, Sakari feels cold again.

## List of graphics
* Sakari
* Wool shirt
* Hand shaped mouse cursor, open and closed hand.

## Implementing the features
* Start with the mouse cursor. Draw a rectangle on where the cursor is and have the rectangle change color when left mouse button is held down. Prevent the cursor from leaving the area so that the wool shirt will not end up out of view later.
* Add the position and size of the shirt. Draw a rectangle to show the position of the shirt.
* Check that you can correctly detect when the cursor is over the shirt by changing the color of the shirt.
* Add two variables that records where on the shirt the cursor is on x and y axii. Using this information implement the dragging of the shirt. When shirt is being dragged, draw it relative to the mouse cursor using the variable.
* Add target area position and size. Check that you can detect when the shirt is positioned correctly relative to the target area. Easy way is to check if the upper left corner aka the position of the shirt is inside the target area. Change the color of target area when this happens.
* When shirt is inside the target area, snap it to the final position. If the shirt is dragged outside the target area, start following the mouse cursor again.
* Add a variable detecting if the shirt has been placed correctly. When the shirt has been released in the correct position, change the screen clearing color.
* Make sure you can start dragging the shirt again after placing it in the correct position and that the background color changes when you do.

## Draw the graphics in the sprite editor
* Use warm colors such as red, orange and yellow for the shirt. Make sure the dimensions of the shirt sprite match the size of the shirt in game.
* To emphazise that Sakari is cold, draw him using cool blue colors. Add a white shirt to make him stand out from the background. You can naturally draw _Sakari_ and their shirt to be something else entirely. Just make sure that Sakari's shape matches that of the shirt.
* Draw the cursors.

## Make sure that player understands what to do
* You can use text, but text is always language dependent. Instead try to make the purpose clear using colours and shapes.
* For example, you can draw a circle around the cursor until player starts moving it to draw attention to it.
* After player starts moving the cursor, draw the attention to shirt by drawing a circle around it.
* And finally, when the shirt has been grapped, draw the circle around Sakari.

## Add juice and decorations
* Juice is anything that makes the game feel and look more interesting and more alive.
* In this game you can enhance the feeling of coldness by using a blue background and drawing thin, sharp shapes over it to capture the feeling of ice.
* Similarly, when the shirt has been placed, use soft shapes and warm colours to create a feeling of warmth and safety.

## Example implementation

This is an example implementation you can check if you feel stuck or want to check how the game could be done.
```lua
-- Constants
DEBUG=false
SPR_SZ=8
SCR_W=240
SCR_H=136
-- Colors
COLD=9
ICE=11
WARM=3
SUN=4
-- Sprites
HAND=0
GRAB=2
HAND_SPR_SZ=2
SAKARI=4
SAKARI_SPR_SZ=4
SHIRT=8
SHIRT_SPR_SZ=4

--Mouse and hand sprite
hand_x=96
hand_y=24
mouse_left=false
hand_sz=HAND_SPR_SZ*SPR_SZ

-- Dragging
dragging=false
drag_x=0
drag_y=0

-- Game state
on_point=false
warm_time=0
first_grab=true

-- Start positions and sizes
shirt_x=30
shirt_y=76
shirt_sz=SHIRT_SPR_SZ*SPR_SZ

sakari_sz=SAKARI_SPR_SZ*SPR_SZ
--center sakari
sakari_x=SCR_W/2-sakari_sz/2
sakari_y=SCR_H/2-sakari_sz/2
--Where the goal is related
--to sakari
goal_offset_x=SPR_SZ/2
goal_offset_y=SPR_SZ/2
goal_sz=SPR_SZ
goal_x=sakari_x-goal_offset_x
goal_y=sakari_y-goal_offset_y

function draw_spr(i,x,y,sz)
	spr(i,x,y,0,1,0,0,sz,sz)
end

function draw_tri(x,y,c)
	tri(x-12,y-10,
	x+20,y+2,
	x,y+14,
	c)
end

function draw_bg(elapsed)
	cls(COLD)
	draw_tri(SCR_W/6,30,ICE)
	draw_tri(SCR_W-20,70,ICE)
	draw_tri(SCR_W/2,20,ICE)
	draw_tri(0,SCR_H-20,ICE)
	if elapsed>1 then
		circ(SCR_W/2,SCR_H/2,elapsed*2,SUN)
		circ(SCR_W/2,SCR_H/2,elapsed,WARM)		
	end
end

function draw_shirt(x,y,sz,guide)
	--guide player to shirt
	if guide then
		circb(x+sz/2,y+sz/2,sz*0.75,WARM)
	end
	draw_spr(SHIRT,x,y,SHIRT_SPR_SZ)
	
	if DEBUG then
		rectb(x,y,sz,sz,5)
	end
end

function draw_goal(x,y,sz,fill)
	if DEBUG then
		if fill then
			rect(x,y,sz,sz,4)
		else
			rectb(x,y,sz,sz,4)
		end
	end
end

function draw_sakari(x,y,sz,warm)
	draw_spr(SAKARI,x,y,SAKARI_SPR_SZ)
	
	if DEBUG then
		rectb(x,y,sz,sz,3)
	end
end

function draw_hand(x,y,sz,grab)
	local hand_spr=HAND
		if grab then
			hand_spr=GRAB
		end
	draw_spr(hand_spr,x,y,HAND_SPR_SZ)
	
	if DEBUG then
		if grab then
			rect(x,y,sz,sz,6)	
		else
			rectb(x,y,sz,sz,6)	
		end
	end
end

function point_in_rect(x,y,rx,ry,rw,rh)
	if x>=rx and x<rx+rw
	and y>ry and y<ry+rh then
		return true
	else
		return false
	end
end

function read_mouse()
	-- we only need x,y and left button
	mouse_x,mouse_y,mouse_left,b,c,d=mouse()
end

function TIC()
	read_mouse()
	
	--mouse is the center of hand
	hand_x=mouse_x+hand_sz/2
	hand_y=mouse_y+hand_sz/2
	
	-- Listen to mouse button
	if mouse_left then
		--mouse is now down, are we dragging?
		if not dragging then
			if point_in_rect(hand_x,hand_y,
				shirt_x,shirt_y,shirt_sz,shirt_sz) then
				-- start dragging and calculate offset
				dragging=true
				first_grab=false
				drag_x=hand_x-shirt_x
				drag_y=hand_y-shirt_y
			end
		end
	else
		-- mouse is not down, were we dragging?
		if dragging then
			dragging=false
		end
	end

	-- When dragging, move the shirt
	if dragging then
		shirt_x=hand_x-drag_x
		shirt_y=hand_y-drag_y
	end
	
	-- Check if shirt is in goal area
	if point_in_rect(shirt_x,shirt_y,
		goal_x,goal_y,goal_sz,goal_sz) 
		then
		on_point=true
		shirt_x=sakari_x
		shirt_y=sakari_y
		
		if warm_time<SCR_H/2 then
			warm_time=warm_time+1
		end
	else
		on_point=false
		
		if warm_time>0 then
			warm_time=warm_time-2
		end
	end			

	draw_bg(warm_time)
	draw_sakari(sakari_x,sakari_y,sakari_sz)
	draw_goal(goal_x,goal_y,goal_sz,on_point)
	draw_shirt(shirt_x,shirt_y,shirt_sz,first_grab)
	draw_hand(mouse_x,mouse_y,hand_sz,mouse_left)
end
```