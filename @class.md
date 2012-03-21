Synopsis:

    @class
    Documentation for the class.

    @class ClassName
    Documentation for the class.

Documents the name of the class; or leaves the name for auto-detection and forces the documented entity to be treated as class.

Example:

```javascript
/**
 * @class Ext.Component
 * @extends Ext.AbstractComponent
 * Base class for all Ext components.
 */
```

## Auto-detection

This tag is auto-detected when class comment is right above `Ext.define`. The following code is equivalent of the above one:

```javascript
/**
 * Provides searching of Components.
 */
Ext.define("Ext.Component", {
    extend: "Ext.AbstractComponent",
    ...
});
```

**Note:** When no `extend:` or `@extends` used with `Ext.define`, the parent class will default to `Ext.Base`. When not using `Ext.define` the parent class will default to `Object`.

Auto-detection of Ext3 style class definition with `Ext.extend` is also supported:

```javascript
/**
 * Provides searching of Components.
 */
Ext.Component = Ext.extend(Ext.AbstractComponent, {
    ...
});
```

Finally a class will be detected when doc-comment is before a variable looking like a class name. This code is again equivalent to the above ones:

```javascript
/**
 * A simple class.
 * @extends Ext.AbstractComponent
 */
Ext.Component = function() {
};
```

Function declaration works too. Here a `Component` class extending `Object` will be detected:

```javascript
/**
 * A simple class.
 */
function Component() {
}
```

But when the last part of the name begins with a lowercase letter, class auto-detection fails:

```javascript
/**
 * I meant this to be a class, but JSDuck thinks it's not.
 */
Ext.supports = {};
```

In such case use the `@class` tags to force JSDuck treat it as class:

```javascript
/**
 * @class
 * I'm a class now.
 */
Ext.supports = {};
```

## @constructor tag inside class

This use is deprecated. See [@constructor][] for details.

[@constructor]: https://github.com/senchalabs/jsduck/wiki/@constructor

## @cfg tags inside class

For backwards compatibility with old ext-doc the class documentation may contain `@cfg` tags:

```javascript
/**
 * @class Ext.Panel
 * The one-and-only panel class.
 *
 * @cfg {Boolean} hidden
 * True if panel should be hidden at first.
 * @cfg {String} title
 * Text to use as the title of the panel.
 */
```

Instead of doing this, JSDuck recommends you document each configuration option separately:

```javascript
/**
 * @class Ext.Panel
 * The one-and-only panel class.
 */

    /**
     * @cfg {Boolean} hidden
     * True if panel should be hidden at first.
     */
    /**
     * @cfg {String} title
     * Text to use as the title of the panel.
     */
```

The code is a bit longer, but it's now consistent with how other members are documented, plus it allows using additional tags like `@private` on each config option separately.

## Other tags inside class

The following tags are specifically meant to be used inside class documentation:

- [@alternateClassName](https://github.com/senchalabs/jsduck/wiki/@alternateClassName)
- [@mixins](https://github.com/senchalabs/jsduck/wiki/@mixins)
- [@requires](https://github.com/senchalabs/jsduck/wiki/@requires)
- [@uses](https://github.com/senchalabs/jsduck/wiki/@uses)
- [@singleton](https://github.com/senchalabs/jsduck/wiki/@singleton)
- [@aside](https://github.com/senchalabs/jsduck/wiki/@aside)
- [@alias](https://github.com/senchalabs/jsduck/wiki/@alias)
- [@ftype](https://github.com/senchalabs/jsduck/wiki/@ftype)
- [@ptype](https://github.com/senchalabs/jsduck/wiki/@ptype)
- [@xtype](https://github.com/senchalabs/jsduck/wiki/@xtype)

Also the following tags work in class context:

- [@private](https://github.com/senchalabs/jsduck/wiki/@private)
- [@ignore](https://github.com/senchalabs/jsduck/wiki/@ignore)
- [@deprecated](https://github.com/senchalabs/jsduck/wiki/@deprecated)
- [@removed](https://github.com/senchalabs/jsduck/wiki/@removed)
- [@author](https://github.com/senchalabs/jsduck/wiki/@author)
- [@docauthor](https://github.com/senchalabs/jsduck/wiki/@docauthor)
- [@inheritdoc](https://github.com/senchalabs/jsduck/wiki/@inheritdoc)

## Class members

Class members (configs, properties, methods, events) are automatically assigned to the class after which they appear in the source code. It's best to explain with an example:

```javascript
/**
 * @property
 * Current height of the Panel.
 */
Ext.Panel.prototype.height = 0;

/**
 * The one-and-only panel class.
 */
Ext.define("Ext.Panel", {
    /**
     * @cfg {String}
     * Text to use as the title of the panel.
     */
    title: false
});
/**
 * Hides the panel.
 */
Ext.Panel.prototype.hide = function() {};

/**
 * The core element class.
 */
Ext.define("Ext.Element", {
    /**
     * @event click
     * Fired when element is clicked on.
     */
});
```

Here the `title` config and `hide` method will be assigned to `Ext.Panel` class while the `click` event will go to `Ext.Element`. The `height` property however does not follow any class, so JSDuck assumes it's global and places it into special `global` class. Normally you don't want to have global properties, so JSDuck prints a warning when such a thing happens.

As can be seen from the code, this property should belong to `Ext.Panel` class. To correct this mistake you can use `@member` to explicitly document where the member belongs:

```javascript
/**
 * @property
 * Current height of the Panel.
 * @member Ext.Panel
 */
Ext.Panel.prototype.height = 0;
```

### Static members

All class members are by default documented as instance members, but methods and properties can also be static. This won't be auto-detected by JSDuck and needs to be explicitly specified using `@static` tag:

```javascript
/**
 * Represents an HTML fragment template.
 */
Ext.define("Ext.Template", {
    statics: {
        /**
         * Creates a template from the passed element's value.
         * @static
         */
        from: function() { ... }
    }
});
```

Note that the current auto-detection doesn't recognize that the method is defined inside the `statics:` block.

Also by default the static members won't be inherited by subclasses. Again JSDuck doesn't recognize the `inheritableStatics:` block and needs to be told explicitly with `@inheritable` tag:

```javascript
/**
 * Represents an HTML fragment template.
 */
Ext.define("Ext.Template", {
    inheritableStatics: {
        /**
         * Creates a template from the passed element's value.
         * @static
         * @inheritable
         */
        from: function() { ... }
    }
});
```

### Member visibility and other common tags

There are three main visibility levels: public, protected and private. Additionally members can be abstract, deprecated, removed, hidden and ignored. By default every documented member is public.

The following tags can be used in all members:

- [@private][] - member which may only be accessed from the the class itself.

- [@protected][] - member which may only be accessed from the class itself and its subclasses.

- [@abstract][] - an implementation for the member must be provided in subclasses.

- [@deprecated][] - member is supported for backwards compatibility and may be removed in future versions.

- [@removed][] - member existed in earlier version but has been removed since. Useful for giving directions to users upgrading from older version.

- [@hide][] - hides a member of a parent class. Useful if child class doesn't support everything parent supports. (One should generally keep the Liskov substitution principle in mind though.)

- [@ignore][] - removes the member completely from documentation. As if the doc-comment never was there.

[@private]: https://github.com/senchalabs/jsduck/wiki/@private
[@protected]: https://github.com/senchalabs/jsduck/wiki/@protected
[@abstract]: https://github.com/senchalabs/jsduck/wiki/@abstract
[@deprecated]: https://github.com/senchalabs/jsduck/wiki/@deprecated
[@removed]: https://github.com/senchalabs/jsduck/wiki/@removed
[@hide]: https://github.com/senchalabs/jsduck/wiki/@hide
[@ignore]: https://github.com/senchalabs/jsduck/wiki/@ignore