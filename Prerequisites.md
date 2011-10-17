A full build of NSubstitute, including document/website generation and packaging, requires the following (in addition to .NET 4.0 development tools):

* [Git](http://git-scm.com/). [Mysys git for Windows](http://code.google.com/p/msysgit/) works well. Git will need to be on your path to work with the rake script that builds the project.
* [Ruby 1.9+](http://ruby-lang.org). Using [RubyInstaller for Windows](http://rubyinstaller.org/) is probably easiest. This will let you use the rake script to build and test the project.
* *[Optional]* To build the documentation as well, you'll need the [RubyInstaller DevKit](http://rubyinstaller.org/add-ons/devkit/) (see [wiki](http://github.com/oneclick/rubyinstaller/wiki/Development-Kit) for details) and the [jekyll](https://github.com/mojombo/jekyll) Ruby gem and its dependencies (run `gem install jekyll`). You can get away without this if you don't need to build and test the documentation.

**Note:** If you have problems with rake and Ruby 1.9.2, see this [StackOverflow answer](http://stackoverflow.com/questions/3614435/cant-find-rake-on-ruby-rails-install) on removing the rake gem and instead using the bundled version of rake.
