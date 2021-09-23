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

_By Dee Schaedler_