*(Updated for JSDuck 4)*

Synopsis:

    @author Some name...

Documents the author of the class or member.

By default JSDuck hides the author information. To make it visible you can override it with a [custom @author tag][custom-tags]. Generally the author information is tracked by the source control anyway and you shouldn't duplicate it, but sometimes you might want to explicitly denote the ownership of a particular class.

[custom-tags]: https://github.com/senchalabs/jsduck/wiki/Advanced-Usage#wiki-custom-tags

Example:

```javascript
/**
 * @class MyClass
 * My neat class.
 * @author John Doe <john@example.com>
 */
