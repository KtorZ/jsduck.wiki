The upcoming JSDuck 5.0 brings a brand new custom tags system. It's much more flexible and powerful than the [old system introduced in JSDuck 3.0][old], but it's not backwards compatible.

To introduce a new `@tag`, you'll need to implement a Ruby class extending from [JsDuck::Tag::Tag][Tag]. Then load the class into JSDuck using the `--tags` option:

    $ jsduck --tags my_custom_tag.rb  ...other.options...

But don't be scared of Ruby. We'll start off with simple boolean tags, that even a monkey can implement.

## Boolean tags

```ruby
require "jsduck/tag/boolean_tag"

class Protected < JsDuck::Tag::BooleanTag
  def initialize
    @key = :protected
    @signature = {:long => "protected", :short => "PRO"}
    super
  end
end
```

[old]: https://github.com/senchalabs/jsduck/wiki/Custom-Tags-(old)
[Tag]: https://github.com/senchalabs/jsduck/blob/doc-tags/lib/jsduck/tag/tag.rb