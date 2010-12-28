`@cfg` documents configuration options passed to class constructor.
The syntax is as follows:

    /**
     * @cfg {Type} name  comment
     */

Like with `[[@property|Property]]` the name and type of a config option can be
inferred from code:

    /**
     * @cfg
     * Wing-speed of a duck in km/h.
     */
    wingSpeed: 15,

In the above case JsDuck detects that the config option is named
`wingSpeed` and its type is `Number`.  Note that the comment starts
after a newline - otherwise `Wing` is listed as config option name.

JsDuck will auto-detect `Number`, `String`, `Boolean`, `RegExp` and
`Function` types. Everything else will be labeled as `Object`.

Finally `@cfg`-s can be part of class doc-comment:

    /**
     * A simpleminded duck.
     *
     * @cfg {Number} wingSpeed  Wing-speed of a duck in km/h.
     * @cfg {String} name  A name for your duck.
     * @cfg {[Egg]} eggs  Eggs to take care of.
     */
    function Duck() {
    }
