# Passing `args` and `tick`
DragonRuby does not natively support object oriented programming. Therefore, the game `tick` and engine `args` will have to be passed to any objects created.

```ruby
class Game
  attr_gtk

  def tick
    # Main game loop code
  end
end

def tick args
  $game ||= Game.new
  $game.args = args
  $game.tick
end
```

_By Dee Schadler_