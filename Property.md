`@property` documents class properties (in JavaScript terminology:
object properties that aren't functions).  The syntax is as follows:

    /**
     * @property {Type} name  comment
     */

Like with `[[@cfg|Cfg]]` the name and type of a property can be
inferred from code:

    /**
     * Wing-speed of a duck in km/h.
     */
    wingSpeed: 15,

In the above case JsDuck detects that the property is named
`wingSpeed` and its type is `Number`.  Note that the comment starts
after a newline - otherwise `Wing` is listed as config option name.

JsDuck will auto-detect `Number`, `String`, `Boolean`, `RegExp` and
`Function` types. Everything else will be labeled as `Object`.

The `@property` tag is only required when you want to document a
function as property or when property name begins with uppercase
letter - by default the first would be documented as method and the
latter as class.

Alternatively you can document property type using `@type`:

    /**
     * @type Number
     * Wing-speed of a duck in km/h.
     */
    wingSpeed: 15,

This is mainly for compatibility with ext-doc, which doesn't support
the `@property {Type}` syntax.
