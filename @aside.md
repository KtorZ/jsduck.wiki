Syntax:

    @aside <type> name>

A special type of cross-references can be created with `@aside` tag to easily link relevant guide, video or example from class documentation:

    /**
     * @class MyClass
     *
     * A class documentation with links to extra materials.
     *
     * @aside guide using-myclass
     * @aside video myclass-tutorial
     * @aside example myclassexample
     */

Use of this tag will result in bubbles like the following:

![Screenshot demonstrating @aside](https://github.com/senchalabs/jsduck/raw/master/opt/aside.png)

All these resources are referenced by the name defined in their corresponding JSON config file. See the [Advanced Usage guide][adv] for details.

[adv]: https://github.com/senchalabs/jsduck/wiki/Advanced-Usage
