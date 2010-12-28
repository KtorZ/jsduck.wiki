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

Methods can be marked static using the `@static` tag.  Currently
static methods look exactly the same as ordinary methods in the
generated documentation.


Private methods
---------------

When method is marked with `@private` tag it won't be included in the
generated documentation.  `@hide`, `@ignore` and `@protected` have the
same effect - mainly supported for compatibility with ext-doc.
