These are all of the placeholder variables used by all of the functions.


```lua
id = 1, 2, 3, etc...-- The number asigned to that joystick.

side = "left" or "right"-- Refers to analog sticks and triggers.

deadzone = 0-1.-- How far do you want to move the analog stick before it registers an input.

button, button2 = "a", "b",... -- The button on the joystick/Gamepad you want to be pressed. You can pass in as many as
--you like. See Input:button() usage for the the list of buttons.

keys = {key1, key2, ...} -- Keys are represented by strings e.g. "space". You can also put in a number, which represents a 

mouse button e.g. 1, 2, or 3 for middle click.

buttonIndex = -- See Input:mapKey() usage.

TorS = "trigger" or "stick"

output = -- See Input:mapKeyAnalog() usage

var, info = -- See Input:index() usage.

left, right, tag = -- See Wasx.help("vibrate")
```