DragonRuby has no native support for rendering sprites at different heights. A simple way to implement this is to batch each layer together into a single draw call, then draw each layer in order.

This is a very simple implementation drawing 3 solid boxes. They render at the correct apparent height, regardless of the order they are created.

```ruby
def tick(args)
  z_layer = Array.new(3) { [] }

  z_layer[2] << { x: 590, y: 310, w: 200, h: 200, r: 0, g: 0, b: 255, primitive_marker: :solid }
  z_layer[0] << { x: 540, y: 260, w: 200, h: 200, r: 255, g: 0, b: 0, primitive_marker: :solid }
  z_layer[1] << { x: 490, y: 210, w: 200, h: 200, r: 0, g: 255, b: 0, primitive_marker: :solid }

  z_draw(args, layers: z_layer)
end

def z_draw(args, layers:, debug: nil)
  args.outputs.primitives << layers if layers
  args.outputs.debug << debug if debug
end
```

Another method is by using DragonRuby's Render Targets.

```ruby
def tick(args)
  args.state.init ||= false
  initialize(args)

  args.outputs.sprites << {x: 0, y: 0, w: 1280, h: 720, path: :layer_0}
  args.outputs.sprites << {x: 0, y: 0, w: 1280, h: 720, path: :layer_1}
  args.outputs.sprites << {x: 0, y: 0, w: 1280, h: 720, path: :layer_2}

  end

def initialize(args)
  args.state.init = true

  args.outputs[:layer_0].solids << { x: 540, y: 260, w: 200, h: 200,
                                     r: 255, g: 0, b: 0,
                                     primitive_marker: :solid }

  args.outputs[:layer_1].solids << { x: 490, y: 210, w: 200, h: 200,
                                     r: 0, g: 255, b: 0,
                                     primitive_marker: :solid }

  args.outputs[:layer_2].solids << { x: 590, y: 310, w: 200, h: 200,
                                     r: 0, g: 0, b: 255,
                                     primitive_marker: :solid }
end
```

_By Dee Schaedler_