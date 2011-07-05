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
source code, or when it starts with uppercase letter.  In suck case
one can explicitly state that it's a method:

    /**
     * Flaps wings and flies away.
     * @method fly
     */
    this.AddMethod("fly", function() {
    });


Parameters
----------

Paremeter names can be inferred from source code, but that's generally
not a big help - you still have to add type and comment manually.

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

