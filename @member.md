Synopsis:

    @member ClassName

Documents the [class][@class] where member belongs to.

Usually member doc-comments follow class doc-comment in which case the membership is auto-detected, but when that's not the case the `@member` tag comes in handy to explicitly say where a member belongs. See [@class][] documentation for more details and examples.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

Example:

```javascript
/**
 * @member Ext.Window
 * Makes the window visible.
 */
function show() {
}
```
