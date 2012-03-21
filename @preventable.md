Synopsis:

    @preventable

Documents a preventable [event][@event]. Returning false from such an event will stop the action, that is supposed to follow the event, from happening.

[@event]: https://github.com/senchalabs/jsduck/wiki/@event

Example:

```javascript
/**
 * @event beforeexpand
 * Fired before panel gets expanded.
 * @preventable
 */
```
