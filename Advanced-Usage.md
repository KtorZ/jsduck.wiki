This page covers some advanced command line options that allow you to create guides, videos and other sections that the [official Ext JS 4 documentation][official] has.

But bear in mind that most of the stuff here is subject to change. The further you read the nastier and hackier it gets. You have been warned.

[official]: http://docs.sencha.com/ext-js/4-0/


## <a name="the-welcome-page"></a>The welcome page

See [Welcome page guide](https://github.com/senchalabs/jsduck/wiki/Welcome-page) for details.

## <a name="class-categories"></a>Class categories

See [Class categories guide](https://github.com/senchalabs/jsduck/wiki/Categories) for details.

## <a name="guides"></a>Guides

See [Guides guide](https://github.com/senchalabs/jsduck/wiki/Guides) for details.

## <a name="videos"></a>Videos

See [Videos guide](https://github.com/senchalabs/jsduck/wiki/Videos) for details.

## <a name="examples"></a>Examples

See [Examples guide](https://github.com/senchalabs/jsduck/wiki/Examples) for details.

## <a name="inline-examples"></a>Inline examples

See [Inline examples guide](https://github.com/senchalabs/jsduck/wiki/Inline-examples) for details.

## <a name="custom-tags"></a>Custom tags

JSDuck 3.0 implements support for custom tags - meant for marking up class-level metadata like author, date, license, version, etc. Each tag is implemented as a Ruby class extending from [JsDuck::MetaTag][meta-tag] (see the file for lot's of documentation in there, also look at the implementation of [builtin tags][]). Here's an example implementation of a `@license` tag:

[meta-tag]: https://github.com/senchalabs/jsduck/blob/master/lib/jsduck/meta_tag.rb
[builtin tags]: https://github.com/senchalabs/jsduck/tree/master/lib/jsduck/tag

```ruby
    require "jsduck/meta_tag"

    class LicenseTag < JsDuck::MetaTag
      def initialize
        # This defines the name of the @tag
        @name = "license"
        # Without this, tag contents will end at first newline
        @multiline = true
      end

      # This will be called with an array of all @license tags on one class.
      # One can make use of the #format method to easily support
      # Markdown and {@link} tags inside the contents of the tag.
      def to_html(licenses)
        "<h2>Licenses:</h2>" + licenses.map {|lic| format(lic) }.join("\n")
      end
    end
```

You then pass the path of this file through `--meta-tags` option to JSDuck.

## <a name="jsduck-config-file"></a>JSDuck config file

Now that you know oh-so-many JSDuck options, it can get tedious to write them all on command line.
Instead you can create a JSON config file like this:

```javascript
{
    "--title": "My personal docs",
    "--welcome": "welcome.html",
    "--warnings": ["-link", "-no_doc"],
    "--": [
        "src/Foo.js",
        "src/Bar.js",
        "src/Baz.js"
    ]
}
```

Note that all the listed paths will be taken relative to the config file itself.
The special "--" option is for passing the input files.

You pass this file to JSDuck using the `--config` option. The result is as if you had called JSDuck with the following options:

    $ jsduck --title "My personal docs" --welcome "welcome.html"
             --warnings -link --warnings -no_doc
             src/Foo.js src/Bar.js src/Baz.js