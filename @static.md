Synopsis:

    @static

Marks member as static. Without this a [class][@class] member is documented as instance member.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

Although Ext4 has a special `statics:` block for defining static properties and method, JSDuck doesn't understand this and needs an explicit `@static` tag to be added to each static member:

```javascript
/**
 * Represents an HTML fragment template.
 */
Ext.define("Ext.Template", {
    statics: {
        /**
         * Creates a template from the passed element's value.
         * @static
         */
        from: function() { ... }
    }
});
```

## Inheritable statics

Also by default the static members won't be inherited by subclasses. Again JSDuck doesn't recognize the `inheritableStatics:` block and needs to be told explicitly with [@inheritable][] tag:

```javascript
/**
 * Represents an HTML fragment template.
 */
Ext.define("Ext.Template", {
    inheritableStatics: {
        /**
         * Creates a template from the passed element's value.
         * @static
         * @inheritable
         */
        from: function() { ... }
    }
});
```

[@inheritable]: https://github.com/senchalabs/jsduck/wiki/@inheritable