This page covers some advanced command line options that allow you to create guides, videos and other sections that the [official Ext JS 4 documentation][official] has.

But bear in mind that most of the stuff here is subject to change. The further you read the nastier and hackier it gets. You have been warned.

[official]: http://docs.sencha.com/ext-js/4-0/


## <a name="the-welcome-page"></a>The welcome page

This is the simplest. Just use `--welcome=path/to/your-page.html`. The file should contain only the `<body>` part of an HTML file. You might also want to include your own stylesheet, which you can place to the `<head>` section using something like that:

    --head-html='<link rel="stylesheet" href="style.css" type="text/css">'


## <a name="class-categories"></a>Class categories

By default the list of classes on the opening page if API documentation is auto-generated based on the namespaces. To have some more control use the `--categories` option to specify a JSON file that defines which classes belong to which categories. The file should have the following structure:

```javascript
    [
        {
            "name": "Components",
            "groups": [
                {
                    "name": "Windows",
                    "classes": [
                        "Ext.MessageBox",
                        "Ext.window.*"
                    ]
                },
                {
                    "name": "Forms",
                    "classes": [
                        "Ext.FormPanel",
                        "Ext.form.*"
                    ]
                },
                ...
            ]
        },
        ...
    ]
```

You can list the classes one-by-one or use the wildcard `*` to let JSDuck include all the classes matching the specified pattern.


## <a name="guides"></a>Guides

To include guides use the `--guides` option to specify a path to a JSON file with the following structure:

```javascript
    [
        {
            "title": "Ext JS 4 Guides",
            "items": [
                {
                    "name": "getting_started",
                    "title": "Getting Started with Ext JS 4",
                    "description": "This introduction to Ext JS 4 explains how you can get started."
                },
                {
                    "name": "class_system",
                    "title": "The Class System",
                    "description": "Creating classes with the new class system in Ext JS 4.x."
                },
                ...
            ]
        },
        ...
    ]
```

Each `name` must refer to a directory residing in the subdirectory `guides/` relative to the location of guides JSON file. Each guide directory must contain a `README.md` file that contains the guide in Markdown format. Also there can be an `icon.png` file that will be used as an icon for the guide in guides index page (otherwise a default icon will be used). Finally the directory can contain image files referenced from the markdown file using the @img tag:

    {@img some-image.png Alt text}

In short, you need the following directory structure for guides:

    somedir/
        guides.json
        guides/
            getting_started/
                README.md
                icon.png
                some-image.png
            class_system/
                README.md
                icon.png


## <a name="videos"></a>Videos

Like with guides you specify a link to JSON file using the `--videos` option. JSON should have the following structore:

```javascript
    [
        {
            "title": "Ext JS",
            "items": [
                {
                    "name": "ext-js-4",
                    "title": "Ext JS 4",
                    "description": "Highlights of the release.",
                    "id": "22863837",
                    "thumb": "http://b.vimeocdn.com/ts/148/397/148397103_200.jpg"
                },
                {
                    "name": "intro",
                    "title": "Introducing Ext JS 4",
                    "description": "Presented by Ed Spencer.",
                    "id": "17666102",
                    "thumb": "http://b.vimeocdn.com/ts/110/118/110118333_200.jpg"
                },
                ...
            ]
        },
        ...
    ]
```

Note that the whole videos thing is currently highly tied with Vimeo. The `id` must be a valid Vimeo video clip ID. `thumb` is a reference to thumbnail image of video.

## <a name="examples"></a>Examples

Again the `--examples` options allows you to specify a JSON file which should have the following structure:

```javascript
    [
        {
            "title": "Combination Examples",
            "items": [
                {
                    "name": "feed-viewer",
                    "title": "Feed Viewer",
                    "description": "RSS feed reader example application.",
                    "url": "feed-viewer/feed-viewer.html",
                    "icon": "feed-viewer/feeds.gif",
                    "status": "updated"
                },
                {
                    "name": "web-desktop",
                    "text": "Web Desktop",
                    "description": "A desktop in the browser using Ext components.",
                    "url": "http://www.example.com/desktop.html",
                    "icon": "http://www.example.com/desktop.gif",
                    "status": "updated"
                },
                ...
            ]
        },
        ...
    ]
```

The `url` specifies the example file relative to `--examples-base-url` option which defaults to `extjs-build/examples/`. You need to copy all the examples by yourself to `jsduck-output/extjs-build/examples/` directory, or into some other directory you specify with `--examples-base-url` option.

Examples are still a big hack... look at the next Inline Examples section for something more solid:

## <a name="inline-examples"></a>Inline examples

In addition to simple syntax-highlighted code blocks that you get by indenting
code by 4 spaces, you can optionally turn them into **live examples**
by adding an @example tag at the beginning of a code block (must also be indented):

```javascript
    /**
     * See the example:
     *
     *     @example
     *     Ext.create('Ext.Button', {
     *         text: 'Click me',
     *         renderTo: Ext.getBody()
     *     });
     */
```

These are useful for demoing visible components.  The code should be stand-alone
and render the component into document body.

To make the inline examples work, you have to create an `extjs-build/` directory
inside the JSDuck output directory. For start, just copy over the full ExtJS SDK
download:

    $ cp -r ext-4.0.7/ jsduck-output/extjs-build

With this in place, the inline examples iframe can load ext-all.js and ext-all.css
from there. That's how the default eg-iframe.html file looks like:

```html
    <!DOCTYPE html>
    <html>
    <head>
        <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
        <title>Sencha Examples</title>
     
        <script type="text/javascript" src="extjs-build/ext-all.js"></script>
        <link rel="stylesheet" type="text/css" href="extjs-build/resources/css/ext-all.css">
     
        <script type="text/javascript">
            function loadInlineExample(code, options, callback) {
                try {
                    document.body.innerHTML = '';
                    eval(code);
                    callback && callback(true);
                } catch (e) {
                    document.body.innerHTML = e;
                    callback && callback(false, e);
                }
            }
        </script>
    </head>
    <body>
    </body>
    </html>
```

You can create a modified version of this file and pass it to JSDuck through `--eg-iframe`
option. The file will then be copied to the directory you specified by `--output` option.
Instead of the default `extjs-build/` dir, you can place the source files to any other
directory and modify the `<script>` and `<link>` tags in eg-iframe.html to point to these.

When the live example is activated the `loadInlineExample` function is called with
the source code of the example, callback function, and an options object which will
contain options written after the @example tag:

    @example preview small frame

In the case of above example you will receive the following options object:

    {preview: true, small: true, frame: true}

Of these the `preview` option is special - it will start up the example in live
preview mode (otherwise it starts in code editor mode). For any other options it's
up to your code inside the iframe of what to do with them.

The callback function is to notify the Docs app whether running of example succeeded
or failed.  This is only required when you want to run examples in batch mode
(enabled with `--tests` option), but for completeness it's better to include it always.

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