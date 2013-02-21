Let's define a `@constant` tag. It should work pretty much like
`@property`, but with the semantic difference of documenting
unchangable values. For example:

```js
/**
 * @constant
 * Acceleration of objects in Earth's gravitational field.
 */
var ACCELERATION = 9.80665;
```
