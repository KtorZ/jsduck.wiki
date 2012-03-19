Synopsis:

    @mixins <name>

Defines classes that are mixed into the documented class.

Example:

```javascript
/**
 * @class Ext.Component
 * Base class for all Ext components.
 * @mixins Ext.util.Observable
 * @mixins Ext.util.Renderable
 */
```

## Auto-detection

This tag is auto-detected when class comment is right above `Ext.define` which contains `mixins:` in its config object. The following code is equivalent of the above one:

```javascript
/**
 * Base class for all Ext components.
 */
Ext.define("Ext.Component", {
    uses: [
        "Ext.util.Observable",
        "Ext.util.Renderable"
    ]
});
```

Defining mixins with object literal is also supported (keys are ignored):

```javascript
/**
 * Base class for all Ext components.
 */
Ext.define("Ext.Component", {
    uses: {
        observable: "Ext.util.Observable",
        renderable: "Ext.util.Renderable"
    }
});
```

Otherwise the auto-detection behaves just like with [@alternateClassName][] tag.

[@alternateClassName]: https://github.com/senchalabs/jsduck/wiki/@alternateClassName
