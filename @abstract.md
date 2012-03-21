Synopsis:

    @abstract

Documents class member as abstract. The implementation for an abstract member must be provided in subclasses.

Example:

```javascript
/**
 * Base class for triangles, rectangles and other shapes.
 */
Ext.define("Shape", {
    /**
     * Calculates the area of the shape.
     * @return {Number}
     * @abstract
     */
    area: function() {
        alert("area() not implemented");
    }
});
```
