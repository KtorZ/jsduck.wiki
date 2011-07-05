Inside comments you can link to classes and class members using the
`{@link}` tag:

    {@link Class#member link text}

For example:

    Look at the {@link Duck} class.  There are methods like
    {@link Duck#fly} and {@link Duck#swim} end even this
    {@link Duck#walk particularly slow method}.

    Now compare it to {@link #move} method of this class, that does
    all the above.

This will produce something like this:

> Look at the **Duck** class.  There are methods like
> **Duck.fly** and **Duck.swim** end even this
> **particularly slow method**.
>
> Now compare it to **move** method of this class, that does
> all of the above.

Sometimes the name is not enough to uniquely identify a class member.
For example `Ext.data.Store` has a `load` method and `load` event.
In such case, prepend `cfg-`, `property-`, `method-` or `event-` to
the member name:

    Listen to the {@link Ext.data.Store#event-load load event}
