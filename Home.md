# Warning! Upgrade Approaching!

The current stable 1.x release of JSLint.NET will be the last version that wraps the [old JSLint](http://old.jslint.com/). From 2.0.0 forward ([beta currently available](https://github.com/benquarmby/jslintnet/wiki/JSLint.NET-2.0-Beta)), JSLint.NET will wrap the new, rebuilt from the ground up version of JSLint. There are many great changes to look forward to including support for ES6 features like `let`.

But most notable for long time users are the option changes. Most switches have been removed and there are some new tolerances to be aware of. For example, functional iteration (i.e. `Array.prototype.forEach`) is preferred over syntactic `for` loops. The later must now be explicitly tolerated.

## How to Prepare

Be advised that both Visual Studio and NuGet will prompt for an automatic upgrade when 2.0.0 is released. **Do not upgrade unless you and your code base are ready!** The best way to prepare is run some code through the [new JSLint online](http://www.jslint.com/) and learn about the [new options](http://www.jslint.com/help.html).

## Feedback

If you have feedback specific to the new warnings JSLint produces **please do not post them here**! Please take them to the [Google+ community] (https://plus.google.com/communities/104441363299760713736).

As always bugs or issues specific to JSLint.NET (i.e. Visual Studio integration) should be posted here.