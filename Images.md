You can include images inside the documentation using the `{@img}` tag:

    {@img path/to/image.png alt text}

By default the images are expected to reside inside the `doc-resources/`
directory.  So if you write:

    {@img fruits/apple.png A tasty apple}

It will be converted to the following HTML:

    <p><img src="doc-resources/fruits/apple.png" alt="A tasty apple"/></p>

When generating the docs, you are expected to ensure this directory exists.
For ExtJS 4 you can simply copy it over from the downloaded release:

    $ jsduck extjs-4.0.2/src --output my-docs
    $ cp -r extjs-4.0.2/docs/doc-resources my-docs/doc-resources

For full control you can use the `--img` command line option to specify
the exact markup `{@img}` tags will be replaced with.
