For JsDuck a constructor is just a [[method]] named "constructor".  So
you can document it just like a method:

    Duck = Ext.extend(Bird, {
      /**
       * Creates new Duck from proper duck egg.
       * @param {DuckEgg} egg  Egg with DNA configuration for new duck.
       */
      constructor: function(egg) {
      }
    });

Or you can use `@constructor` to document it within a class comment:

    /**
     * A walking and quacking duck.
     *
     * @constructor
     * Creates new Duck from proper duck egg.
     * @param {DuckEgg} egg  Egg with DNA configuration for new duck.
     */
    function Duck(egg) {
    }

Like with other methods, constructor documentations are also inherited.
So you don't have to repeat that constructor takes a config object for every
child class.