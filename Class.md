In the most simple and common case you would document a class with a
plain doc-comment without any @tags at all:

    /**
     * A duck, not just a stupid bird.
     */
    Duck = Ext.extend(Bird, {

JsDuck infers `@class` and `@extends` from the code, so the above
doc-comment is equivalent to:

    /**
     * @class Duck
     * @extends Bird
     *
     * A duck, not just a stupid bird.
     */
    Duck = Ext.extend(Bird, {

Inferring `@extends` only works when `Ext.extend` is used as in above.
For example the following doesn't work:

    /**
     * That's a ducking class.
     */
    function Duck() {
    }
    Ext.extend(Duck, Bird, {

In this case JsDuck is still able to identify class name, but not the
name of the class it extends.  In such case you should use the
`@extends` explicitly:

    /**
     * @extends Bird
     * My father was a bird.
     */
    function Duck() {
    }

NB! JsDuck assumes that all class names start with uppercase letter.
When yours don't, then use `@class` to document the name explicitly.


Singletons
----------

Use `@singleton` to mark class as singleton.

    /**
     * There is only one superduck. Behold, mortal!
     * @singleton
     */
    SuperDuck = {
    };

Unlike with ext-doc, `@singleton` tag doesn't have to come after class
comment.

xtype
-----

When class has ExtJS xtype defined, it can be documented using `@xtype`:

    /**
     * This duck is typed.
     * @xtype duck
     */
    Duck = Ext.extend(Bird, {

Author
------

`@author` tag is recognized and author name is shown in class-documentation header.

    /**
     * This duck is typed.
     * @author Rene Saarsoo
     */
    Duck = Ext.extend(Bird, {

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

ExtJS 4 syntax support
----------------------

Initial support is available for the new Ext.define() syntax from ExtJS 4:

    /**
     * My Ext4 window
     */
    Ext.define("MyWindow", {
        extend: "Ext.window.Window",
        mixins: {
            observable: 'Ext.util.Observable',
            floating: 'Ext.util.Floating'
        },
        ...
    });

Currently only `extend` and `mixins` are supported, other special config options are ignored.