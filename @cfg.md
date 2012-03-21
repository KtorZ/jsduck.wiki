Synopsis:

    @cfg
    Documentation for the config option.

    @cfg name
    Documentation for the config option.

    @cfg {Type} name
    Documentation for the config option.

    @cfg {Type} name (required)
    Documentation for the config option.

    @cfg {Type} [name="default value"]
    Documentation for the config option.

    @cfg {Type} name.subproperty
    Documentation for the config option subproperty.

Documents the config option: its name, type and default value.

Example:

```javascript
/**
 * @cfg {Boolean} [hidden=false]
 * True to hide panel initially.
 */
```

## Auto-detection

See the auto-detection documentation for [@property][]. The only difference with config options is that you need to always include `@cfg` tag - otherwise it will be treated as a property.

[@property]: https://github.com/senchalabs/jsduck/wiki/@property

## Objects and functions as config options

The syntax is the same as used for `@param` tag:

```javascript
/**
 * @cfg user A user record
 * @cfg user.name The name of the user.
 * @cfg user.email The email of the user.
 */
user: {},
```

See [@param][] for more details. Configs of Function type are an odd case, but if you really want to, you can have them and even document the parameters.

[@param]: https://github.com/senchalabs/jsduck/wiki/@param

## Required config options

All config options (as the name tells) are optional by default. To document them as required add `(required)` after the name:

```javascript
/**
 * @cfg {Ext.data.Store} store (required)
 */
```

## Accessors

Ext4 generates get/set accessor methods for the configs defined inside `config: {}` block. JSDuck doesn't recognize this automatically, so an [@accessor][] tag needs to be added to each such config. For evented accessors the [@evented][] tag is also needed.

[@accessor]: https://github.com/senchalabs/jsduck/wiki/@accessor
[@evented]: https://github.com/senchalabs/jsduck/wiki/@evented
