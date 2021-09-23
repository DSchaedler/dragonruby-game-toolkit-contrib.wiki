DragonRuby has no native support for returning a random integer in a given range.

```ruby
def randr(min, max)
  rand(max - min + 1) + min
end
```

_By Dee Schaedler_