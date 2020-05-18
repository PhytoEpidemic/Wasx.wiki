```lua
function love.load()
	
	Player = {
		id = 1,
		x = 0,
		y = 0,
		rotation = 0
	}

	local Input = Wasx.new(Player.id)

	Input:mapKeyAnalog("stick","left",{x = 0, y = -1},{"w"})		
	Input:index("move",{input = "axes", keys = {"a"}, side = "left", output = {x = -1, y = 0}})
	Input:mapKeyAnalog("stick","left",{x = 0, y = 1},{"s"})
	Input:mapKeyAnalog("stick","left",{x = 1, y = 0},{"d"})
	Input:index("swapWeapon",{input = "buttonOnce", buttons = {"y"}, keys = {"f"}})
	Input:index("mainWeapon",{input = "trigger", keys = {"space",1}, side = "right", output = 1})
	Input:index("turn",{input = "angle", side = "right"})
	--Input:saveKeyMappings("KeyMappings","default")
	--Input:loadKeyMappings("KeyMappings","default")

	Player.Input = Input

end

function love.update(dt)

	Player.Input:updateData(dt)
	local action = Player.data
	
	Player.x = Player.x+action.move.x
	Player.y = Player.y+action.move.y
	
	if action.swapWeapon then
		--Your code.
	end

	if action.mainWeapon > 0.5 then
		--Shoot!
		Player.Input:vibrate({1, 0, 0.2}, {1, 0.5, 0.2}, "shooting")
	end
	if Player.Input.useGamepad then
		Player.Rotation = action.turn
	else
		--You can make other controls for when there is no Gamepad being used.
		--e.g. make the Player look at the mouse cursor.
	end

end

function love.draw()

	--Use your imagination.

end
```