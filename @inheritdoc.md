Synopsis:

    @inheritdoc [<reference>]

Provides means for copying documentation from another class or member.

For example you have documented a config option extensively in parent class:

```javascript
/**
 * @cfg
 * Some very long documentation...
 */
shape: 'line',
```

But in subclass you want to change the default value of the config. Now it would be good if the documentation of subclass reflected this change, but you don't want to duplicate the long documentation again. That's where `@inheritdoc` steps in:

```javascript
/**
 * @cfg
 * @inheritdoc
 */
shape: 'rectangle'
```

Another common use of `@inheritdoc` is defining an alias for some method. For example `Ext.each` is alias for `Ext.Array.each`. In such case specify the class and member to inherit:

```javascript
/**
 * @member Ext
 * @method each
 * @inheritdoc Ext.Array#each
 */
Ext.each = Ext.Array.each
```

Finally you can reference a member from the currect class:

```javascript
/**
 * @method each
 * @inheritdoc #forEach
 */
```
