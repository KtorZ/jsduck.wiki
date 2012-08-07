Synopsis:

    @chainable

Documents a [method][@method] as chainable. Such a method must **always** return `this` so one can call another method of this same class on the return value. If the method can exit without returning `this` it shouldn't be marked as chainable.

[@method]: https://github.com/senchalabs/jsduck/wiki/@method

Example:

```javascript
/**
 * Shows the component
 * @return {Ext.Component} this
 * @chainable
 */
show: function() {
    this.setVisible(true);
    return this;
},
/**
 * Highlights the component temporarily with yellow color.
 * @return {Ext.Component} this
 * @chainable
 */
highlight: function() {
    this.setBackground("yellow").wait(1000).clear();
    return this;
}

// Then looking at the docs one can safely chain these methods:
myComponent.show().highlight();
```
