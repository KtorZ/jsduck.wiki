Synopsis:

    @removed
    Some description...

    @removed 2.0 Some description...

Documents a class or member that existed in some previous version but has been removed since.

The `@removed` tag may be optionally followed by a version number denoting since when the item is unavailable.

Example:

```javascript
/**
 * @member Ext
 * @method reg
 * Registers new xtype.
 * @removed 4.0 Use the new `alias:` config of class system instead.
 */
```

- For still functioning classes/members see: [[@deprecated]]
- For experimental new features see: [[@experimental]]
