Synopsis:

    @aside guide <name>
    @aside video <name>
    @aside example <name>

A special type of cross-references can be created with `@aside` tag to easily link relevant guide, video or example from class documentation. For example given these `@aside` tags:

    /**
     * @class Ext.Class
     * Handles class creation throughout the framework.
     *
     * @aside guide class-system-guide
     * @aside video class-system-video
     */

And given that guides.json and videos.json contain the following entries:

            {
                "name": "class-system-guide",
                "title": "The Class System",
                "description": "Tells you all you need to know..."
            },

            {
                "id": "33437222",
                "name": "class-system-video",
                "title": "Class System",
                "description": "A complete picture of everything...",
                "thumb": "http://b.vimeocdn.com/ts/226/999/226999489_200.jpg"
            },

The documentation of Ext.Class will display the following blocks of additional info:

![Screenshot demonstrating @aside](https://github.com/senchalabs/jsduck/raw/master/opt/aside.png)

See the [Advanced Usage guide][adv] for more details on guides, videos, and examples config files.

[adv]: https://github.com/senchalabs/jsduck/wiki/Advanced-Usage
