Writing documentation is hard.  Writing good documentation is even harder.
And for most developers there's a constant pressure to concentrate on all
other more important things besides the documentation.  There's never enough
time for writing docs.

And that's why JSDuck aims to make the process of writing documentation as
painless as possible.

First off JSDuck allows you to [Markdown][] for structuring your text:

    /**
     * Returns description of the time of the day.
     *
     * Different heuristics are used to come up with the **most** appropriate
     * wording for the current user.
     *
     * @return {String} Possible return values are:
     *
     * - midday
     * - late night
     * - early morning
     * - just before lunch
     * - tea time
     */
    getDayTime: function() {

[Markdown]: http://daringfireball.net/projects/markdown/syntax

You can also use HTML, because Markdown allows embedding of HTML, which will
come in handy if you have a lot of legacy documentation written for [ext-doc][].

Second, JSDuck tries to infer as much information from code as possible.
For this it looks at the code that immediately follows the doc-comment.
To see this in action, we have to get into the details...

## Classes

Documenting an Ext JS 4 class will be a breeze if you are using the standard
`Ext.define` syntax:

    /**
     * A duck, not just a stupid bird.
     */
    Ext.define("Duck", {
        extend: "Bird",
        mixins: {
            observe: 'Ext.util.Observable',
            fly: 'Fliable'
        },
        alternateClassName: ['JustDuck', 'MyDuck'],
        alias: 'widget.duck',
        singleton: true,

JSDuck will automatically recognize that this is a doc-comment for class `Duck` and will also understand all the special class configs.

But JavaScript is a dynamic language and there are bazillion ways to define a class.  JSDuck will only auto-detect all these properties when you strictly follow the above form.  But don't lose hope, you can always use @tags to say things explicitly:

    /**
     * @class Duck
     * A duck, not just a stupid bird.
     * @extends Bird
     * @mixins Ext.util.Observable
     * @mixins Fliable
     * @alternateClassName JustDuck
     * @alternateClassName MyDuck
     * @xtype duck
     * @singleton
     */
    (function() {
        this.Duck = {
            extend: "Bird",
            mixins: {
                observe: 'Ext.util.Observable',
                fly: 'Fliable'
            },
            alternateClassName: ['JustDuck', 'MyDuck'],
            alias: 'widget.duck',
            singleton: true,

JSDuck also supports `Ext.extend` syntax from Ext JS 3, automatically detecting the name of the class and parent:

    /**
     * A duck, not just a stupid bird.
     * @xtype duck
     */
    Duck = Ext.extend(Bird, {
        ...
    });
    Ext.reg('duck', Duck); // register xtype

Finally, JSDuck will assume a class definition when doc-comment is followed by assignment to a variable that looks like a class name (begins with uppercase letter):

    /**
     * A simple class.
     */
    namespace.MyClass = {};

It can also be a named function:

    /**
     * A simple class.
     */
    function MyClass(){};

Lastly there are few properties of classes that can't be auto-detected:

- `@hide` or `@private` marks the class as being for internal use only.
- `@author` and `@docauthor` allow documenting the names of code and documentation authors. You might want to check out the `--meta-tags` command line option for specifying additional tags like these.

