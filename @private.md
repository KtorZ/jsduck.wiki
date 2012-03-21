Synopsis:

    @private

Documents the visibility of a member as private. Private members may only be used from within the class itself.

In [class][@class] context it marks the class that's only meant to be used internally by the software package.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

Example:

```javascript
/**
 * @class beforeexpand
 * Private utility class that manages the internal Shadow cache.
 * @private
 */
Ext.define("Ext.ShadowPool", {
    /**
     * The pool of shadows.
     * @orivate
     */
    shadows: [],

    /**
     * Adds a shadow to the pool.
     */
    push: function(sh) {
        this.shadows.push(sh);
    }
});
```

See also [@protected][] for documenting members that may also be accessed from subclasses.

[@protected]: https://github.com/senchalabs/jsduck/wiki/@protected