Synopsis:

    @event [<name>]
    Documentation for the event.

Documents an event (the name of the event can be left for auto-detection).

Example:

```javascript
/**
 * @event click
 * Fired when element is clicked on.
 * @param {Ext.Element} el Target element of the click.
 * @param {Ext.EventObject} e The event object.
 */
```

See [@param][] for further details on documenting event parameters.

[@param]: https://github.com/senchalabs/jsduck/wiki/@param

## Auto-detection

Event name is auto-detected when doc-comment with `@event` is followed by a string:

```javascript
this.addEvents(
    /**
     * @event
     * Fired when element is clicked on.
     */
    "click"
);
```

or when followed by a property literal key:

```javascript
this.addEvents({
    /**
     * @event
     * Fired when element is clicked on.
     */
    click: true
});
```

But the `@event` tag itself can never be left off entirely.