Many arguments of these API calls are optional. Official documentation is linked above each code sample.

[Keyboard](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/06-keyboard.md) - [List of Keys](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/06-keyboard.md#list-of-keys)\
`args.inputs.keyboard.a` - Returns true if the "a" key is pressed.\
`args.inputs.keyboard.key_down.a` - Returns true the first frame the "a" key is pressed.\
`args.inputs.keyboard.key_held.a` - Returns true every frame the "a" key is pressed.\
`args.inputs.keyboard.key_up.a` - Returns true the first frame the "a" key is released.

`args.inputs.keyboard.truthy_keys` - Array containing all keys that are pressed.

[Mouse](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/07-mouse.md)\
`args.inputs.mouse.x` - Returns current x location of the mouse pointer.\
`args.inputs.mouse.y` - Returns current y location of the mouse pointer.

`args.inputs.mouse.click` - Returns true every frame the mouse is clicked. "click" is aliased with "down".\
`args.inputs.mouse.up` - Returns true every frame the mouse is not clicked.

`args.inputs.mouse.click.points.x` - Returns the x value of the last mouse click. - [Source](https://dragonruby-docs.readthedocs.io/en/latest/tutorials/hello-world/#part-3)\
`args.inputs.mouse.click.points.y` - Returns the y value of the last mouse click. - [Source](https://dragonruby-docs.readthedocs.io/en/latest/tutorials/hello-world/#part-3)


`args.inputs.mouse.button_left` - Returns true every frame the Left mouse button is clicked.\
`args.inputs.mouse.button_middle` - Returns true every frame the Middle mouse button is clicked.\
`args.inputs.mouse.button_right` - Returns true every frame the Middle mouse button is clicked.

`args.inputs.mouse.wheel` - Returns true every frame the Mouse Wheel is being used.\
`args.inputs.mouse.wheel.x` - Returns the value of left or right mouse wheel movement.\
`args.inputs.mouse.wheel.y` - Returns the value of up or down mouse wheel movement.

[Controller](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/08-controllers.md) - [List of Buttons](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/08-controllers.md#list-of-keys)\
`args.inputs.controller_one` - Reference to Controller 1.\
`args.inputs.controller_two` - Reference to Controller 2

`args.inputs.controller_one.key_down.a` - Returns true the first frame the "a" button is pressed.\
`args.inputs.controller_one.key_held.a` - Returns true every frame the "a" button is pressed.\
`args.inputs.controller_one.key_up.a` - Returns true the first frame the "a" button is released.

`args.inputs.controller_one.truthy_keys` - Array containing all buttons that are pressed.