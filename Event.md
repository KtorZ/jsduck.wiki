Events are a documented a bit like [[methods|Method]], but the `@event` tag is
mandatory:

    /**
     * @event
     * Fired when duck starts to fly.
     * @param {Number} speed  Wingspeed in km/h.
     */
    "liftoff",

In the above case the name of the event is inferred from code, but it
can be stated explicitly too, like `@event liftoff`.


Parameters
----------

Using the standard `@param` tag.
