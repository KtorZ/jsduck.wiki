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

Each `name` must refer to a directory residing in the subdirectory `guides/` relative to the location of guides JSON file. Each guide directory must contain a `README.md` file that contains the guide in Markdown format.

In short, here's and example directory structure for guides:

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
                example.zip

## Icon

If guide directory contains an `icon.png` file, it will be used as an icon for the guide in guides index page (otherwise a default icon will be used).

## Images

Guide-related images can be placed directly inside the guide directory and linked with and `{@img}` tag:

    {@img some-image.png Alt text}

One can also use the Markdown image syntax to include images from any URL:

    ![Alt text](http://example.com/logo.png)

But `{@img}` tag should be preferred for local images as JSDuck will warn you about missing images referenced that way, while the Markdown image references aren't checked at all.

## Links

To reference API classes and members use the {@link} tag as you would inside API docs:

    See {@link Ext.Panel#title title} config for details.

To link other guides, use Markdown links in the form of:

    Check out [Class System Guide](#!/guide/class_system) for additional reading.

You can link examples and videos in a similar way.

For all other links, also use the Markdown links. See the next section for linking to resources inside guide directory.

## Other resources

You can include any other files inside the guide directory, and all of these will be copied over into JSDuck output directory.

But to link those resources, you need to use Markdown links with URL-s in form of `guides/<guide-name>/<your-file>`. For example:

    [Download MVC example](guides/class_system/example.zip)

