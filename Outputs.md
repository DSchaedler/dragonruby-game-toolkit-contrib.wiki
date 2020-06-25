Many arguments of these API calls are optional. Official documentation is linked above each code sample.

[Labels](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/02-labels.md)\
`args.outputs.labels << [x_position, y_position, string, size, alignment(0,1,2), color_red, color_green, color_blue, alpha, font file]`

[Solids and Borders](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/03-solids-and-borders.md)\
`args.outputs.solids << [x_position, y_position, width, height, color_red, color_green, color_blue, alpha]`\
`args.outputs.borders << [x_position, y_position, width, height, color_red, color_green, color_blue, alpha]`

[Lines](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/04-lines.md)\
`args.outputs.lines << [x1_position, y1_position,  x2_position, y2_position, color_red, color_green, color_blue, alpha]`

[Sprites](https://github.com/DragonRuby/dragonruby-game-toolkit-contrib/blob/master/deploy_template/mygame/documentation/05-sprites.md)\
Sprites have many optional arguments. This is the minimum code required to draw one. Visit the official documentation for additional information.\
`args.outputs.sprites << [x_position, y_position, width, height, sprite file]`

[Sounds](https://dragonruby-docs.readthedocs.io/en/latest/97-cheatsheet/#sounds-argsoutputssounds)\
`args.outputs.sounds << filename` - Plays Sounds\
`.wav` files will play once.\
`.ogg` files will loop.\
`args.gtk.queue_sound 'soundfile.ogg'` - Plays a `.ogg` file once.