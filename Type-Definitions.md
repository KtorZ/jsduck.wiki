Type definitions (specified like `{Number/String}`) must follow a rigid specification.

JSDuck supports a basic syntax which is used throughout ExtJS documentation and the syntax supported by Google Closure Compiler.

## The basic syntax

This list covers what you can do with the basic syntax:

- `{"blah"}` - a string value "blah".
- `{42}` - a number value 42.
- `{Ext.Element}` - a single Ext.Element.
- `{Ext.Element/Object}` - a single Ext.Element or plain object
- `{String[]}` - array of strings.
- `{String[][]}` - 2D array of strings.
- `{Boolean/"top"/"bottom"}` - either boolean, or String "top" or "bottom".
- `{String...}` - variable number of string arguments.

These of course can be combined. For example:

- `{String[]/Number[]...}` - variable number of string or number arrays.

Multiple types can be separated by either a slash (`/`) or a pipe (`|`). Whichever you choose, be consistent within your project.

## Google Closure Compiler Type Expressions

For more expressive power [Google Closure Compiler Type Expressions][gcc] allow you to write complex type expressions like this:

- `{function((number|string), RegExp=): boolean}` - a function taking two arguments (first a number or string, second a RegExp which is optional) and returning a boolean.

[gcc]: https://developers.google.com/closure/compiler/docs/js-for-compiler#types

## Foreign types
It could be useful to reference types that are not part of your app but that would rather be defined
in another API (Such as Backbone.js or Appcelerator). Then, it is possible to refer to a type under
a defined namespace in the following way :

- `{<namespace>: <URL-extension> [<displayed-text>]}`

Namespaces have to defined via the `--foreign-types` option; More than one namespace might be
supplied and all will act as aliases for APIs base URL. The syntax for declaring a new namespace is
the following :

- `<namespace>  ~>  <base-URL>`

which as to be supplied as an argument of the `--foreign-types` option. 

The **<URL-extension>** represents the prefix that has to be appended to the **<base-URL>** to form 
a valid link. Also, if the API url system does'nt match types names, you could supplied a text 
that should be displayed (in fact, the type's name that would appear in the doc) using the 
**<displayed-text>** parameter. If not supplied, the **<URL-extension>** will be used as text. 

For instance, if you want to refer to *Appcelerator* specific types, you can call `jsduck` with the
option :

- `--foreign-types = "appcelerator  ~>  http://docs.appcelerator.com/titanium/3.0/#!/api/"`

And then, in your doc blocks comments : 

```JavaScript
/**
* Tell something about a controller, probably a valuable piece of information. 
*
* @param {appcelerator: Alloy.Controller} myController My awesome controller
* @return {boolean}
*/
```

NB: This syntax will not lead to a warning of you are referencing an unexisting type in the
targetted API, or, if your urls are invalid; It is your responsability to ensure the consistency.

## Type names

JSDuck will also check that you don't reference any unknown types.  For example if you specify `{Foo}` and you don't have class Foo included to you documentation, JSDuck will produce a warning. Warnings aren't thrown for JavaScript primitive types:

- `boolean`
- `number`
- `string`
- `undefined`
- `void`

for built-in JavaScript types:

- `Object`
- `String`
- `Number`
- `Boolean`
- `RegExp`
- `Function`
- `Array`
- `Arguments`
- `Date`
- `Error`
- `null`

and for few DOM types:

- `HTMLElement`
- `XMLElement`
- `NodeList`
- `TextNode`
- `CSSStyleSheet`
- `CSSStyleRule`
- `Event`

To make JSDuck ignore some other type names use `--external=Foo,Bar,...`

To document a variable that can be of any type whatsoever, use the `Mixed` type. But try to keep its use to the minimum, always prefer the `{Foo/Bar/Baz}` or `{Foo|Bar|Baz}` syntax to list possible types.
