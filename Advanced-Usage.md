This page covers some advanced command line options that allow you to create guides, videos and other sections that the [official Ext JS 4 documentation][official] has.

But bear in mind that most of the stuff here is subject to change. The further you read the nastier and hackier it gets. You have been warned.

[official]: http://docs.sencha.com/ext-js/4-0/


## The welcome page

This is the simplest. Just use `--welcome=path/to/your-page.html`. The file should contain only the `<body>` part of an HTML file. You might also want to include your own stylesheet, which you can place to the `<head>` section using something like that:

    --head-html='<link rel="stylesheet" href="style.css" type="text/css">'


## Class categories

By default the list of classes on the opening page if API documentation is auto-generated based on the namespaces. To have some more control use the `--categories` option to specify a JSON file that defines which classes belong to which categories. The file should have the following structure:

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

You can list the classes one-by-one or use the wildcard `*` to let JSDuck include all the classes matching the specified pattern.


## Guides

To include guides use the `--guides` option to specify a path to a JSON file with the following structure:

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

Each `name` must refer to a directory residing in the subdirectory `guides/` relative to the location of guides JSON file. Each guide directory must contain a `README.md` file that contains the guide in Markdown format. Also there should be an `icon-lg.png` file that will be used as an icon for the guide in guides index page. Finally the directory can contain image files referenced from the markdown file using the @img tag:

    {@img some-image.png Alt text}

In short, you need the following directory structure for guides:

    somedir/
        guides.json
        guides/
            getting_started/
                README.md
                icon-lg.png
                some-image.png
            class_system/
                README.md
                icon-lg.png


## Videos

Like with guides you specify a link to JSON file using the `--videos` option. JSON should have the following structore:

    [
        {
            "title": "Ext JS",
            "items": [
                {
                    "id": "22863837",
                    "title": "Ext JS 4",
                    "description": "Highlights of the release.",
                    "thumb": "http://b.vimeocdn.com/ts/148/397/148397103_200.jpg"
                },
                {
                    "id": "17666102",
                    "title": "Introducing Ext JS 4",
                    "description": "Presented by Ed Spencer.",
                    "thumb": "http://b.vimeocdn.com/ts/110/118/110118333_200.jpg"
                },
                ...
            ]
        },
        ...
    ]

Note that the whole videos thing is currently highly tied with Vimeo. The `id` must be a valid Vimeo video clip ID. `thumb` is a reference to thumbnail image of video.

## Examples

Again the `--examples` options allows you to specify a JSON file which should have the following structure:

    [
        {
            "title": "Combination Examples",
            "items": [
                {
                    "text": "Feed Viewer",
                    "url": "feed-viewer/feed-viewer.html",
                    "icon": "feeds.gif",
                    "desc": "RSS feed reader example application.",
                    "status": "updated"
                },
                {
                    "text": "Web Desktop",
                    "url": "desktop/desktop.html",
                    "icon": "desktop.gif",
                    "desc": "A desktop in the browser using Ext components.",
                    "status": "updated"
                },
                ...
            ]
        },
        ...
    ]

The `url` specifies the example file relative to the directory where the JSON file is. `icon` refers to a file in directory `shared/screens/`. You need to copy all the examples by yourself to `jsduck-output/extjs/examples/` directory.

Examples are just one big hack currently...

## Custom tags

JSDuck 3.0 implements support for custom tags - meant for marking up class-level metadata like author, date, license, version, etc. Each tag is implemented as a Ruby class extending from JsDuck::MetaTag. Here's an example implementation of a `@license` tag:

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

You then pass the path of this file through `--meta-tags` option to JSDuck.
