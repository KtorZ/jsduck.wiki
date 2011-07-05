JSDuck is best tuned for documenting classes defined in ExtJS 4 style:

    /**
     * A duck, not just a stupid bird.
     */
    Ext.define("Duck", {
        extend: "Bird",
        mixins: {
            observe: 'Ext.util.Observable',
            fly: 'Flyable'
        },
        alternateClassName: ['JustDuck', 'MyDuck'],
        alias: 'widget.duck',

The class name and all its other properties are inferred from source
code, but if you want to, you can use @tags to document them
explicitly:

    /**
     * @class Duck
     * @extends Bird
     * @mixin Ext.util.Observable
     * @mixin Flyable
     * @alternateClassName JustDuck
     * @alternateClassName MyDuck
     * @xtype duck
     *
     * A duck, not just a stupid bird.
     */

That's of course a lot more work, so you better let JSDuck detect it
all from code.  These @tags are useful when you're not using
Ext.define to define your class.  For example in ExtJS 3 code you
need to document some things more explicitly:

    /**
     * @alternateClassName JustDuck
     * @xtype duck
     *
     * A duck, not just a stupid bird.
     */
    Duck = Ext.extend(Bird, {
        ...
    });
    JustDuck = Duck; // create alternate classname
    Ext.reg('duck', Duck); // register xtype

As you can see, the `Ext.extend` syntax is also understood by JSDuck,
so the class name and parent class are detected, but xtypes and
alternate class names need to be documented explicitly.  You can also
define classes in plain JavaScript way:

    /**
     * @extends Bird
     *
     * A duck, not just a stupid bird.
     */
    function Duck() {
    }
    Duck.prototype = new Bird();

This time JSDuck can only infer the name of the class.  You can also
use an assignment of an anonymous function:

    /**
     * A duck, not just a stupid bird.
     */
    var Duck = function() { }

But the following won't work:

    /**
     * A duck, not just a stupid bird.
     */
    duck = function() { }

That's because JSDuck assumes class names start with an uppercase
letter.  If you really want to have a classname that doesn't
correspond to the common convention, use the `@class` tag.  Otherwise
the above will be treated as a documentation of a function.


Singletons
----------

Use `@singleton` to mark class as singleton.

    /**
     * @singleton
     * There is only one superduck. Behold, mortal!
     */
    SuperDuck = {
    };

Authors
-------

`@author` documents the author of the class, `@docauthor` names the
person who wrote the documentation for the class:

    /**
     * @author Rene Saarsoo <rene@example.com>
     * @docauthor Nick Poulden
     * This duck is typed.
     */
    Ext.define('Duck', {

Currently author names aren't shown inside the generated docs, they
are only included to the JSON export.

Class members
-------------

Classes can contain several types of members:

* [[Constructor]]
* [[Config options|Cfg]]
* [[Properties|Property]]
* [[Methods|Method]]
* [[Events|Event]]

The class doc-comment itself can also contain
`[[@constructor|Constructor]]` and `[[@cfg|Cfg]]` to document the
first two.

Every non-class doc-comment following a class doc-comment will be
considered a member of that class unless they explicitly state that
they belong to some other class using the `@member` tag:

    /**
     * The great duck class
     */
    function Duck() {
    }

    /**
     * A gallop() method for Horse class.
     * @member Horse
     */
    Horse.prototype.gallop = function() {
    }

    /**
     * A fly() method for Duck class.
     */
    Duck.prototype.fly = function() {
    }
