The standard way to install on most platforms is to just install the jsduck gem:

    $ gem install jsduck

## Linux

If you encounter errors during gem installation, you may need to install the header files for compiling extension modules for Ruby 1.9. For Debian systems you'll need the `ruby1.9-dev` package. For Red Hat / CentOS / Fedora use the `ruby-devel` package.

## Mac OS X

You need a C/C++ compiler in your system to compile some of the JSDuck dependencies. The simplest route is to install the [Xcode command line tools][xcode] from App store (you don't need the full Xcode, just command line tools will suffice). Or you could try installing [GCC][] instead.

The Ruby 1.8 that comes with OS X can work fine, however some users have reported problems with it and have found a solution in upgrading to Ruby 1.9 using [RVM][].

If you install Ruby 1.9, use this command:

    rvm install 1.9.3 --with-gcc=gcc

See [Cannot compile ruby 1.9.3](http://stackoverflow.com/questions/14592945/cannot-compile-ruby-1-9-3) for more information. 

[xcode]: https://developer.apple.com/xcode/
[GCC]: https://github.com/kennethreitz/osx-gcc-installer
[RVM]: https://rvm.io/

## Windows

For **Windows** users out there, there are two main options.

- [Download the single exe file with everything bundled together][downloads] (simple).
- Install Ruby and then the JSDuck gem (read forward, but be brave).

To install JSDuck through gem, you first need Ruby.

Grab the latest **Ruby installer** from [rubyinstaller.org][]. Run it and make sure Ruby executable gets added to your `PATH`.

You also need to install the **Development Kit** to be able to build native extensions - download it from the same site, then follow the [installation instructions][] (be careful when using the self-extracting exe - if you don't give it a new directory name, it will unpack all files to the current directory, which you probably don't want).

To be able to install JSDuck you need some additional tweaks.
Go and [download therubyracer gem and v8 lib][rubyracer] that stereobooster has built for
windows. You need to manually install this special rubyracer version instead of
the one from rubygems as the latter simply won't work on Windows. To install:

    > gem install therubyracer-0.11.0beta1-x86-mingw32.gem

To make it actually work you need `v8.dll` somewhere in your
system. Extract the `lib_v8.3.11.9.zip` take the `v8.dll` inside it
and place into the `bin` directory of your Ruby installation (other
dirs that are on your PATH can work too, but I've found this to be the
most sensible place to put it).

Similarly the latest **rdiscount** fails to build on Windows. Install an
older version manually:

    > gem install rdiscount -v 1.6.8

Then go and download a special [JSDuck windows gem][downloads] and install it:

    > gem install jsduck-4.6.2.win.gem

If this all worked, then go buy yourself a beer, you really deserve it after making through all this hassle. I'd by you one by myself when I met you in person. You are my hero.

## Problems?

If the install still didn't succeed don't blame yourself. Go [file a bug report][bugs] and I'll try to help you out.

[downloads]: https://sourceforge.net/projects/jsduck/files/
[rubyinstaller.org]: http://rubyinstaller.org/downloads/
[installation instructions]: https://github.com/oneclick/rubyinstaller/wiki/Development-Kit
[rubyracer]: https://github.com/stereobooster/therubyracer/downloads
[bugs]: https://github.com/senchalabs/jsduck/issues