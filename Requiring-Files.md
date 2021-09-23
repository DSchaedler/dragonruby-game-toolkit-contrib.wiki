The preferred method to require files is to create a file named `require.rb`, which is then required by `main.rb`.

**require.rb**
```ruby
require 'app/lib/library_one.rb'
require 'app/lib/library_two.rb'
require 'app/lib/library_three.rb'

require 'app/other_file.rb'
```

**main.rb**
```ruby
require 'app/require.rb'

def tick args
  # Main code body here
end
```

_By Dee Schaedler_