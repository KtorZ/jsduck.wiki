The upcoming JSDuck 5.0 brings a brand new custom tags system. It's
much more flexible and powerful than the [old system introduced in
JSDuck 3.0][old], but it's not backwards compatible.

To introduce a new `@tag`, you'll need to implement a Ruby class
extending from [JsDuck::Tag::Tag][Tag]. Then load the class into
JSDuck using the `--tags` option:

    $ jsduck --tags my_custom_tag.rb  ...other.options...

But don't be scared of Ruby. We'll start off with simple boolean tags,
that even a monkey can implement.

## Boolean tags

Let's define an `@inner` tag, which we could use label methods which
can't be accessed outside of class. For example:

```js
/**
 * Escapes regular expression metacharacters inside a string.
 * @param {String} str Input string.
 * @return {String} Escaped string.
 * @inner
 */
function escapeRe(str) {
    ...
}
```

We call such tags *boolean tags* because they just either exist inside
a doc-comment or not. And here's how to implement this one:

```ruby
require "jsduck/tag/boolean_tag"

class Inner < JsDuck::Tag::BooleanTag
  def initialize
    @pattern = "inner"
    @signature = {:long => "inner", :short => "in"}
    super
  end
end
```

Because boolean tag is such a common pattern, there is a special
[BooleanTag][] class that we can extend. Inside the class we define an
`initialize` method (a constructor in Ruby world), define some member
variables and call the superclass method to do some additional setup.

- `@pattern` defines a name of a tag to detect inside doc-comments.
- `@signature` defines the labels to display in final documentation.
  The following screenshot should clarify the effects of it:

![Screenshot of @inner tag rendering](images/inner-01.png)

As you can see the `:long` field defines the longer label to display
after member name, and `:short` is for the label in dropdown menu.

## Some HTML output

But maybe just the label "inner" isn't quite enough. Let's add a
little descriptive text to each inner method, to make things extra
clear.

For this we need to implement a `to_html` method on our tag class, and
define an `@html_position` variable to mark the spot where we would
like our HTML to be injected:

```ruby
require "jsduck/tag/boolean_tag"

class Inner < JsDuck::Tag::BooleanTag
  def initialize
    @pattern = "inner"
    @signature = {:long => "inner", :short => "in"}
    @html_position = POS_DOC + 0.1
    super
  end

  def to_html(context)
    "<p>This is an inner method, only accessible within the class itself.</p>"
  end
end
```

Inside the `to_html` method we just return some static HTML. `to_html`
also takes a parameter, but we'll ignore it for now.

The `@html_position` is a more interesting beast.  The
[JsDuck::Tag::Tag][Tag] class defines `POS_*` constants for all the
builtin tags.  When defining a custom tag, we want its HTML to be
positioned relative to the builtin tags.  So we reference the
`POS_DOC` which defines the position of the main documentation block
and add a small number to it to have the HTML of our tag be positioned
right after it.

The result will look as follows:

![Screenshot of @inner tag rendering with text](images/inner-02.png)

## A touch of style

The above results looks quite lame though.  There's just this gray
label and line of text that's indistinguishable from the rest of the
documentation.  We need to spice things up with some CSS:

```ruby
require "jsduck/tag/boolean_tag"

class Inner < JsDuck::Tag::BooleanTag
  def initialize
    @pattern = "inner"
    @signature = {:long => "inner", :short => "in"}
    @html_position = POS_DOC + 0.1
    @css = <<-EOCSS
      .signature .inner {
        color: orange;
        background: transparent;
        border: 1px solid orange;
      }
      .inner-box {
        border-color: orange;
      }
    EOCSS
    super
  end

  def to_html(context)
    <<-EOHTML
      <div class='rounded-box inner-box'>
      <p>This is an inner method, only accessible within the class itself.</p>
      </div>
    EOHTML
  end
end
```

As one might guess we assign a string of CSS to the `@css` field
(using ruby [heredoc syntax][heredoc]).

`.signature .inner` rule will assign styles to the small labels.

In `to_html` we wrap our paragraph inside a div with two class names:

- `rounded-box` is a builtin helper class that turns the div into nice
  box woth rounded corners.
- `inner-box` is a class we make up by ourselves to add some
  additional styles on top of what `rounded-box` provides.

The result will have a touch of orange, just as expected:

![Screenshot of @inner tag rendering with styles](images/inner-03.png)

## Single-line tags

Now lets implement a `@see` tag for creating a list of see-also
links. This tag will work much like the `{@link}` tag, but does not
require curly braces. Like this:

```js
    /**
     * Shows the component.
     * @see My.Class#hide
     * @see My.Class#setVisible
     */
    show: function() {
```

This time we will inherit our tag class directly from
[JsDuck::Tag::Tag][Tag], and we'll need to implement a method to parse
the text after the `@see` tag:

```ruby
require "jsduck/tag/tag"

class See < JsDuck::Tag::Tag
  def initialize
    @pattern = "see"
    @html_position = POS_DOC + 0.1
  end

  def parse_doc(parser)
    link = parser.match(/.*$/)
    return { :tagname => :see, :href => link }
  end
end
```

The `parse_doc` method gets passed a `parser` object on which various
methods can be invoked to do the actual parsing. It should return a
hash with data it gathered through parsing.

The `match` method tries to match the given regular expression at the
current scan pointer position. When it succeeds, it returns the
matching string and advances the scan pointer.

For our first attempt we just match until the end of line, and save
the result in :href field inside the hash that we return.

Final:

```ruby
require "jsduck/tag/tag"

class See < JsDuck::Tag::Tag
  def initialize
    @tagname = :see
    @pattern = "see"
    @html_position = POS_DOC + 0.1
  end

  def parse_doc(p)
    {
      :tagname => :see,
      :href => p.hw.match(/.*$/),
    }
  end

  def process_doc(h, tags, pos)
    h[:see] = tags.map {|t| t[:href] }
  end

  def format(h, formatter)
    h[:see] = h[:see].map {|link| formatter.format("{@link "+link+"}") }
  end

  def to_html(h)
    [
      "<h2>See also:</h2>\n",
      "<ul>",
      h[:see].map {|link| "<li>"+link+"</li>" },
      "</ul>"
    ].flatten.join
  end
end
```

## Custom member types

Let's define a `@constant` tag. It should work pretty much like
`@property`, but with the semantic difference of documenting
unchangable values. For example:

```js
/**
 * Acceleration of objects in Earth's gravitational field.
 * @constant
 */
var ACCELERATION = 9.80665;
```

TODO...

[old]: https://github.com/senchalabs/jsduck/wiki/Custom-Tags-(old)
[Tag]: https://github.com/senchalabs/jsduck/blob/doc-tags/lib/jsduck/tag/tag.rb
[BooleanTag]: https://github.com/senchalabs/jsduck/blob/doc-tags/lib/jsduck/tag/boolean_tag.rb
[heredoc]: http://en.wikibooks.org/wiki/Ruby_Programming/Here_documents
