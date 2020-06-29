Official Documentation is listed above each code sample.

## Engine State

[Args' State](https://dragonruby-docs.readthedocs.io/en/latest/97-cheatsheet/#args-state-argsstate)\
`args.state` - Game state storage location.\
`args.state.tick_count` - Returns the number of frames/ticks since execution began.

## API Functions

[Numeric](https://dragonruby-docs.readthedocs.io/en/latest/97-cheatsheet/#numericelapsed)\
`.elapsed? #` - Returns true when args.state.tick count is equal to or greater than a provided value.

[Entities and Collision](https://dragonruby-docs.readthedocs.io/en/latest/10-entities-and-collisions/)\
`.intersects_rect(rect)?` - Returns true if the object intersects a rectangle.

[Labels](https://dragonruby-docs.readthedocs.io/en/latest/97-cheatsheet/#labels-argsoutputslabels)\
`args.gtk.args.calcstringbox("string", font size, font file)` - Determine the size of text on screen. Returns an array `[x_size, y_size, width, height]`

## GTK
[GTK](https://dragonruby-docs.readthedocs.io/en/latest/97-cheatsheet/#gtk)\
`gtk.current_framerate` - Returns the current framerate.\
`gtk.pin_to_30fps?` - Returns true if gtk is pinned to 30 FPS.\
`gtk.pause!` - Pauses GTK Engine.\
`gtk.unpause!` - Unpauses GTK Engine.\
`gtk.paused` - Returns true if GTK Engine is paused.\
`gtk.paused=` - Allows you to change value of pause
