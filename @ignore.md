Synopsis:

    @ignore

Completely ignores a class or member.

When used on [class][@class] the whole class together with all its members will be removed from documentation.

When used on member the doc-comment is parsed as usual, but is then thrown away and not added to any class.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

Example:

```javascript
/**
 * The actual implementation.
 * @ignore
 */
function foo() {
}

return {
  /**
   * Here are the actual docs for #foo.
   */
  foo: function() {
    foo.apply(this, arguments);
  }
}
```