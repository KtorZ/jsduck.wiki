Synopsis:

    @uses <name>

Defines classes that the documented class uses.

Example:

```javascript
/**
 * @class Ext.panel.Table
 * Basis of both TreePanel and GridPanel.
 * @uses Ext.selection.RowModel
 * @uses Ext.grid.header.Container
 */
```

## Auto-detection

This tag is auto-detected when class comment is right above `Ext.define` which contains `uses:` in its config object. The following code is equivalent of the above one:

```javascript
/**
 * Basis of both TreePanel and GridPanel.
 */
Ext.define("Ext.panel.Table", {
    uses: [
        "Ext.selection.RowModel",
        "Ext.grid.header.Container"
    ]
});
```

Otherwise the auto-detection behaves just like with [@alternateClassName][] tag.

[@alternateClassName]: https://github.com/senchalabs/jsduck/wiki/@alternateClassName
