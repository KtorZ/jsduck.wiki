Often we want to create a tag that uses syntax like this:

    @mytag {Type} name=default

That's what we call a standard tag and there's a quick and
handy way to parse such tags. Best explained with an example.

Let's define a `@constant` tag which will work just like a
`@property`, but with the semantic difference of documenting
unchangeable values. For example:

```js
/**
 * @constant {Number} GRAVITY=9.80665
 * Acceleration of objects in Earth's gravitational field.
 */
```

Here's our implementation:

```ruby
require "jsduck/tag/tag"
require "cgi"

class Constant < JsDuck::Tag::Tag
  def initialize
    @tagname = :constant
    @pattern = "constant"
    @member_type = {
      :title => "Constants",
      :position => MEMBER_POS_CFG - 0.1,
      :icon => File.dirname(__FILE__) + "/constant.png",
    }
  end

  def parse_doc(scanner, position)
    scanner.standard_tag({
      :tagname => :constant,
      :type => true,
      :name => true,
      :default => true,
    })
  end

  def process_doc(context, tags, pos)
    t = tags[0]
    context[:name] = t[:name]
    context[:type] = t[:type]
    context[:default] = t[:default]
  end

  def to_html(member, cls)
    member_link(member) + " : " + CGI.escapeHTML(member[:default])
  end
end
```

Here, instead of implementing all the complex parsing logic for
extracting the type, name and default value, we simply reuse the
builtin `scanner.standard_tag` method, which will parse out the
fields we specify in our configuration, which can contain the
following:

- `:tagname` - the name of the tag itself.
- `:type` - type definition in curly brackets like `{String/Number}`.
- `:name` - name of the member.
- `:default` - default value after the name like `="some string"`.
- `:optional` - allows name and default value to be wrapped in
  square brackets like `[myvar=15]`, meaning it's optional.

In the case of our `@constant` tag we specified all the options
except optionality (constants must always have a value).  When
parsing our code example, the `standard_tag` method will return
the following hash:

```ruby
{
  :tagname => :constant,
  :type => "Number",
  :name => "GRAVITY",
  :default => "9.80665"
}
```

Later in `process_doc` we assign those values separately to the `context`
hash and JSDuck will already know how to treat them.

Finally in `to_html` we print out the name of our constant and it's
value (which we also escape with Ruby's standard HTML escaping routine),
so the result looks like this:

![Screenshot of custom constant member type](images/constant-01.png)