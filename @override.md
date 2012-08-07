*(Available since JSDuck 4.0)*

Synopsis:

    @override OverriddenClassName

Documents an Ext JS 4 style override. When used in [class][@class] doc-comment all the members of the class will be moved over to the class identified by `OverriddenClassName` as if they were defined inside that class. The class with the `@override` tag will not show up in documentation.

[@class]: https://github.com/senchalabs/jsduck/wiki/@class

## Auto-detection

One should rarely need to use the @override tag directly as the `override:` property inside `Ext.define()` is auto-detected.

```javascript
/** */
Ext.define("My.Element.Override", {
    override: "Ext.dom.Element",

    /** An additional method for Ext.dom.Element */
    blowUp: function() {
        // amazing graphics manipulation code here
    }
};
```

The `blowUp` method will be moved over to `Ext.dom.Element` and the `My.Element.Override` class itself will be discarded from documentation. Though the method will get a small note saying that it originates from an override named `My.Element.Override`. If the `Ext.dom.Element` already has a `blowUp` method, then the documentation from the override will be appended to the docs of that method.

The above code is equivalent to the following:

```javascript
/**
 * @class My.Element.Override
 * @override Ext.dom.Element
 */
  /**
   * @method blowUp
   * An additional method for Ext.dom.Element
   */
```
