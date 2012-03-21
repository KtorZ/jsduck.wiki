Synopsis:

    @uses ClassName

Defines classes that the documented class requires.

Example:

```javascript
/**
 * @class Ext.panel.Table
 * Basis of both TreePanel and GridPanel.
 * @requires Ext.selection.RowModel
 * @requires Ext.grid.header.Container
 */
```

## Auto-detection

This tag is auto-detected when class comment is right above `Ext.define` which contains `requires:`. The following code is equivalent of the above one:

```javascript
/**
 * Basis of both TreePanel and GridPanel.
 */
Ext.define("Ext.panel.Table", {
    requires: [
        "Ext.selection.RowModel",
        "Ext.grid.header.Container"
    ]
});
```

Otherwise the auto-detection behaves just like with [@alternateClassName][] tag.

[@alternateClassName]: https://github.com/senchalabs/jsduck/wiki/@alternateClassName
