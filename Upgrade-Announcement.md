# Warning! Upgrade Approaching!

**Update:** If you have seen this message before, please note that one last version on the 1.x line - [v1.8.4](https://github.com/benquarmby/jslintnet/releases/tag/v1.8.4) - has just been released to improve support for Visual Studio 2012 only environments.

The current stable 1.x release of JSLint.NET will be the last version that wraps the [old JSLint](http://old.jslint.com/). From 2.0.0 forward ([beta currently available](https://github.com/benquarmby/jslintnet/releases/tag/v2.0.0-beta5)), JSLint.NET will wrap the new, rebuilt-from-the-ground-up version of JSLint.

There are many great changes to look forward to including support for ES6 features like `let`. There are also several [breaking changes](https://github.com/benquarmby/jslintnet/wiki/JSLint.NET-2.0-Beta).

## How to Prepare

Be advised that both Visual Studio and NuGet will prompt for an automatic upgrade when 2.0.0 is released. **Do not upgrade unless both you and your code base are ready!**

The best way to prepare is run some code through the [new JSLint online](http://www.jslint.com/) and learn about the [new options](http://www.jslint.com/help.html). Douglas Crockford's [The Better Parts](https://www.youtube.com/watch?v=bo36MrBfTk4) talk from JSConfUY is also an excellent primer for what you can expect.

It will be possible stay on the 1.x version of JSLint.NET for as long as necessary, but no bug fixes or new features will be added there.

## Feedback

If you have feedback specific to the new warnings JSLint produces **please do not post them here**! Please take them to the [Google+ community](https://plus.google.com/communities/104441363299760713736) where Douglas Crockford can respond directly.

As always, any bugs or issues specific to JSLint.NET (i.e. MSBuild or Visual Studio integration) should be posted here.