* The file `src/core/Error.js` documents `Ext.handleError` method. But
  that doc-comment doesn't follow a @class definition, nor does it
  contain @member, nor is it marked with @private, @hide, or @ignore.
  Therefore this method is simply not included in official ExtJS
  documentation.

* The file `src/ext-core/src/core/Ext.js` has a doc-comment that says
  "Removes a DOM node from the document." but it contains no @tags and
  is followed by another doc-comment.  The result is that official ExtJS
  documentation simply lists a nameless property of `Ext` class.

* For some reason `@see` is only used inside normal comments, not in
  doc-comments.  There are only 7 of these though.

* Two uses of `@member` also name the item itself.  For example `@member
  Ext apply` - although that's pretty much useless as that is followed
  by code from which we can infer that the name should be `apply` plus
  it's preceded by `@class Ext` so a member declaration shouldn't be
  needed at all.  The other example is `@member Ext.Element
  getTextWidth`, again followed by code that says the same thing.  Given
  this silliness, JsDuck currently only supports the form `@member
  ClassName`.

* In `src/util/Date.js` method `a` is documented as a public method, but it
  shouldn't be - it is the internal implementation of one of the parseCodes.

* In `ContainerLayout.js` there is a doc-comment inside private method
  `setContainer` documenting an if-statement.