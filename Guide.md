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

