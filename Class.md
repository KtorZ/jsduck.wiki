In the most simple and common case you would document a class with a
plain doc-comment without any @tags at all:

    /**
     * My pretty panel with rainbowish colors.
     */
    ColorPanel = Ext.extend(Ext.Panel, {

JsDuck infers `@class` and `@extends` from the code, so the above
doc-comment is equivalent to:

    /**
     * @class ColorPanel
     * @extends Ext.Panel
     *
     * My pretty panel with rainbowish colors.
     */
    ColorPanel = Ext.extend(Ext.Panel, {

Infering `@extends` only works when `Ext.extend` is used as in above.
For example the following doesn't work:

    /**
     * My pretty panel with rainbowish colors.
     */
    function ColorPanel() {
    }
    Ext.extend(ColorPanel, Ext.Panel, {

In this case JsDuck is still able to identify class name, but not the
name of the class it extends.  In such case you should use the
`@extends` explicitly:

    /**
     * @extends Ext.Panel
     * My pretty panel with rainbowish colors.
     */
    function ColorPanel() {
    }

NB! JsDuck assumes that all class names start with uppercase letter.
When yours don't, then use `@class` to document the name explicitly.


Singletons
----------

Use `@singleton` to mark class as singleton.

    /**
     * List of all available colors
     * @singleton
     */
    ColorRegistry = {
    };

Unlike with ext-doc, `@singleton` tag doesn't have to come after class
comment.

xtype
-----

When class has ExtJS xtype defined, it can be documented using `@xtype`:

    /**
     * List of all available colors
     * @xtype colorpanel
     */
    ColorPanel = Ext.extend(Ext.Panel, {

At the moment xtype information is not shown in generated documentation.


Class members
-------------

Classes can contain several types of members:

* [[Constructor]]
* [[Config options|Cfg]]
* [[Properties|Property]]
* [[Method]]s
* [[Event]]s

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
