We'll start our tutorial with a boolean tag, that even a monkey can implement.

## Basics

Let's define an `@inner` tag, which we could use to label methods
which can't be accessed outside of class. For example:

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

[BooleanTag]: https://github.com/senchalabs/jsduck/blob/doc-tags/lib/jsduck/tag/boolean_tag.rb
[heredoc]: http://en.wikibooks.org/wiki/Ruby_Programming/Here_documents
