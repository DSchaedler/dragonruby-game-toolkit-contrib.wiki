DragonRuby has no native support for returning a random integer in a given range. A simple way to implement this uses only basic math.

```ruby
def randr(min, max)
  rand(max - min + 1) + min
end
```

_By Dee Schaedler_