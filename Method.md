Documenting a method is straight-forward:

    /**
     * Flaps wings and flies away.
     * @param {Number} speed  Wingspeed in km/h.
     * @param {Boolean} silently  (optional) True to not quack on his way.
     * @return {Boolean} true on success
     */
    fly: function(speed, silently) {
    },

Like with `[[@property|Property]]` the `@method` tag is generally not
needed, except when the name of the method can't be inferred from
source code, or when it starts with uppercase letter.  In such a case
one can explicitly state that it's a method:

    /**
     * Flaps wings and flies away.
     * @method fly
     */
    this.AddMethod("fly", function() {
    });


Parameters
----------

When no `@param` tag used in doc-comment, parameter names are inferred
from source code.  The following method will have names of its two
parameters listed in the docs:

    /**
     * Flaps wings and flies away.
     */
    fly: function(speed, silently) {

When `@param` is used, parameter names found from code are ignored.
The following code will document just one parameter, the other one will
remain hidden:

    /**
     * Flaps wings and flies away.
     * @param {Number} speed Wingspeed in km/h.
     */
    fly: function(speed, silently) {

Parameters can be marked optional by including "(optional)" into
comment.

Return value
------------

`@return` (alias `@returns`) defines the type of return value.


Static methods
--------------

Methods can be marked static using the `@static` tag.  Static methods
are listed in generated docs in a separate subsection of methods.

By default static methods aren't inherited.  Use the `@inheritable`
tag to allow it:

    inheritableStatics: {
        /**
         * My static method that is inherited.
         * @static
         * @inheritable
         */
        foo: function() { ... }
    },

Private methods
---------------

When method is marked with `@private` tag it won't be included in the
generated documentation.  `@hide` and `@ignore` have the same effect.


Protected methods
-----------------

Method can be marked with `@protected` to have it listed in the API docs,
but to signify that it should only be called by child classes.


Deprecated methods
------------------

Deprecated methods should be marked with `@deprecated`:

    /**
     * Moves the duck.
     * @deprecated 2.0 Use {@link #move} instead
     */
    walk: function() {

The tag is optionally followed by a version number, since
when the method is deprecated, and a text to display
as the deprecation message.