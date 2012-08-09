*(Updated for JSDuck 4)*

Synopsis:

    @abstract

Documents a [class][@class] or member as abstract.

In class context it means that the class shouldn't be instantiated as not all its members are implemented and without them the class is dysfunctional. The implementation must be provided by a subclass.

In member context it means that the member is not implemented in this class. An abstract member is usually part of abstract class.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

Example:

```javascript
/**
 * Shows the component
 * @abstract
 */
show: function() {
    alert("not implemented");
},
```
