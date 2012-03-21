Synopsis:

    @accessor

Generates documentation for getters and setters of a [config option][@cfg].

[@cfg]: https://github.com/senchalabs/jsduck/wiki/@cfg

Ext4 generates get/set accessor methods for the configs defined inside `config: {}` block. JSDuck doesn't recognize this automatically, so an `@accessor` tag needs to be added to each such config:

```javascript
Ext.define("MyClass", {
    config: {
        /**
         * @cfg {Ext.data.Store} store (required)
         * The store to use for this view.
         * @accessor
         */
        store: undefined
    }
});
```

JSDuck will then generate documentation for the getters and setters as if you had written:

```javascript
Ext.define("MyClass", {
    config: {
        /**
         * @cfg {Ext.data.Store} store (required)
         * The store to use for this view.
         * @accessor
         */
        store: undefined
        /**
         * @method setStore
         * Sets the value of {@link #store}.
         * @param {Ext.data.Store} store
         */
        /**
         * @method getStore
         * Returns the value of {@link #store}.
         * @return {Ext.data.Store}
         */
    }
});
```

Additionally the config options may be defined inside `eventedConfig:` block. In such case you also need to include an [@evented][] tag:

```javascript
Ext.define("MyClass", {
    eventedConfig: {
        /**
         * @cfg {Ext.data.Store} store (required)
         * The store to use for this view.
         * @accessor
         * @evented
         */
        store: undefined
    }
});
```

This will result in documentation for event `<cfg-name>change` to be created. In the above case it's as if you had also documented the following event:

```javascript
/**
 * @event storechange
 * Fires when the {@link #store} configuration is changed by {@link #setStore}.
 * @param {MyClass} this The MyClass instance.
 * @param {Ext.data.Store} value The new value being set.
 * @param {Ext.data.Store} oldValue The existing value.
 */
```

[@evented]: https://github.com/senchalabs/jsduck/wiki/@evented