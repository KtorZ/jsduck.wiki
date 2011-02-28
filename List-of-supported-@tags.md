* [[@class|Class]]
* [[@extends|Class]]
* [[@singleton|Class]]
* [[@cfg|Cfg]]
* [[@constructor|Constructor]]
* [[@property|Property]]
* [[@type|Property]]
* [[@method|Method]]
* [[@event|Event]]
* [[@param|Method]]
* [[@return|Method]] alias @returns
* [[@static|Method]]
* [[@author|Class]]
* [[@xtype|Class]]
* [[@member|Class]]
* [[{@link}|Links]]

* @markdown is ignored - JsDuck defaults to Markdown anyway.

* @ignore, @hide, @private, @protected - in JsDuck implementation
  @ignore, @hide and @protected are considered aliases for @private.
  (Some usage stats from ExtJS source: @hide 306 times, @private 199
  times, @ignore 11 times.)

Unsupported:

* @namespace - Looks useless to me and indeed ExtJS source doesn't use
  it at all.

Some links:

* [ext-doc @tags](http://code.google.com/p/ext-doc/wiki/TagSpecification)
* [jsdoc-toolkit @tags](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference)

