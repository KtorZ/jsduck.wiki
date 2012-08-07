*(Updated for JSDuck 4.x)* 

For hacking fork it from github (if your really plan do develop, you should
create your own fork in github and clone from that):

    $ git clone git://github.com/senchalabs/jsduck.git

The main development currently goes to JSDuck 4.x which is in the `esprima-parser`
branch. The `master` branch is for JSDuck 3.x, reserved for small important fixes.
So go ahead and switch to the `esprima-parser` branch.

JsDuck depends on [json][], [RDiscount][], [parallel][] and [therubyracer][].
Those you should already have if you have jsduck installed.

In development [Rake][] is used for building, [RSpec][] for tests, [compass][]
for compiling the stylesheets, and [Sencha SDK tools][sdk-tools] for combining
JavaScript files. The last one you need to download separately, the first three
are just a gem-install away:

    $ gem install rake rspec compass

For first smoke test. Run the testsuite:

    $ cd jsduck
    $ rake

If everything is green continue with some configuration.  Copy an
ExtJS 4 download inside template/extjs directory (you might just
create a symlink if you wish so):

    $ cp -r path/to/extjs-4.1.1 template/extjs

Now create a file `sdk-vars.rb` inside the jsduck directory.  Use the
following template:

```ruby
# path to Ext JS 4 build
EXT_BUILD='/path/to/extjs-4.1.1'
# path to Touch 2 build
TOUCH_BUILD='/path/to/touch-2.0.1'
# where to output the docs
OUT_DIR='/path/to/ouput/dir'
# path to SDK (for developers at Sencha)
SDK_DIR='/path/to/SDK'
```

These config options define the input and output directories for the
ext4 rake task.  Now run the task:

    $ rake ext4

This will generate a development/debug version of the docs app into
the output directory you specified in `sdk-vars.rb` file.  Open up the
directory in your web browser and see if everything looks fine.  (This
task only creates the class documentation, don't worry about guides,
examples, etc being missing, and the index page of api docs blank).

This rake task is most suitable when developing the JavaScript side of
the app, as it only symlinks the files in template/ directory,
allowing you to modify the files there and see the results by just
refreshing the browser window (and not having to run the rake task
again and again).

If you are a Sencha developer, use the `sdk` and `touch2` tasks instead
to generate either extjs or touch docs from the corresponding branches
in SDK repository.

Happy hacking.

[json]: http://flori.github.com/json/
[RDiscount]: https://github.com/rtomayko/rdiscount
[parallel]: https://github.com/grosser/parallel
[therubyracer]: https://github.com/cowboyd/therubyracer
[RSpec]: http://rspec.info/
[Rake]: http://rake.rubyforge.org/
[compass]: http://compass-style.org/
[sdk-tools]: http://www.sencha.com/products/sdk-tools/

## Working on Windows

First get yourself some Ruby. For example visit rubyinstaller.org and grab the latest installer from the [download page][]. Run it and make sure Ruby executable gets added to your `PATH`. You also need to install the development kit to be able to build native extensions - download it from the same site, then follow the [installation instructions][] (be careful when using the self-extracting exe - if you don't give it a new directory name, it will unpack all files to the current directory, which you probably don't want).

If you don't yet have git, get [Git for Windows][wingit] first. Then continue with the main hacking guide at the top of the page.

[download page]: http://rubyinstaller.org/downloads/
[installation instructions]: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit
[wingit]: http://msysgit.github.com/

## Building the gem file

Update JSDuck version number and release date in `jsduck.gemspec` and version number in `jsduck/lib/options.rb`. Then simply run the gem task:

    $ rake gem

You can't push new versions of JSDuck into rubygems.org by yourself. See the "Contributing your changes" section below.

## Building Windows executable

You need a working Ruby installation on your Windows machine and the [ocra][] gem which is used for creating the actual .exe.

Install latest JSDuck:

    gem install jsduck

Locate the jsduck executable in gems directory and build it with ocra. Something like this:

    ocra --gem-full C:\Ruby193\lib\ruby\gems\1.9.1\gems\jsduck-4.0.0\bin\jsduck

Test the executable.

    jsduck.exe -o docs --verbose --builtin-classes

Rename to the correct version and upload to your place of choice.

[ocra]: https://github.com/larsch/ocra

## Contributing your changes

Please follow the coding style already established in existing Ruby, JavaScript and SCSS files.

Set your editor to trim trailing spaces or do it manually.

In JavaScript use `Ext.Array.forEach` instead of a `for` loop, unless you can demonstrate considerable performance benefit of the latter in particular case. Multiple `var` statements should be preferred to one long `var` at the beginning of a function. And use some linting tool to unsure you have no trailing commas or missing semicolons.

Each class and every public method in it must have a doc-comment `/** */`. A public method is any method that is called or meant to be called from outside the class itself. Other methods may be also commented, but if you comment them with doc-comment, include `@private` tag. Also, try to comment your CSS. In Ruby just make sure you document the public methods, use the `private` keyword to distinguish others.

Format your commit messages with a well established convention of short summary line + longer description. For example, follow this guide: [A Note About Git Commit Messages][commits]. If you change multiple things, do multiple commits. In general more granular commits are preferred, but if it's just one large change, it's fine having it as one large commit.

Last, but not least, you need to sign the [Sencha Contributor License Agreement][cla] - otherwise we won't accept your code into this SenchaLabs project. (It basically gives Sencha rights to use your contributions however it pleases.)

[commits]: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
[cla]: http://www.sencha.com/cla