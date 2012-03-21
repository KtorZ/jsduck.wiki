Synopsis:

    @constructor
    Documentation for constructor.

Allows documenting the constructor within [class][@class] documentation.

This tag is provided for backwards compatibility with old ext-doc. Don't use it for new code. Instead document a [method][@method] named `constructor` (see below).

[@class]: https://github.com/senchalabs/jsduck/wiki/@class
[@method]: https://github.com/senchalabs/jsduck/wiki/@method

Example:

```javascript
/**
 * @class Ext.Panel
 * The one-and-only panel class.
 *
 * @constructor
 * Creates a new Panel instance.
 * @param {Object} [config] Configuration.
 */
```

JSDuck will treat everything following `@constructor` as being part of a `constructor` method. The above is equivalent of documenting a method named `constructor` inside the class:

```javascript
/**
 * The one-and-only panel class.
 */
Ext.define("Ext.Panel", {
    /**
     * Creates a new Panel instance.
     * @param {Object} [config] Configuration.
     */
    constructor: function() {
    }
});
```

This is the recommended way of documenting the constructor.
