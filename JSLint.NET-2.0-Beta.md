A new beta of JSLint.NET is coming soon, and the first thing you should know is that it is full of breaking changes. It wraps Douglas Crockford's new ES6 version of [JSLint](http://www.jslint.com/) which is a complete rewrite of the original and is itself in beta at the time of writing. Read the [original announcement](https://plus.google.com/+DouglasCrockfordEsq/posts/aeJGSb7zheb) and [follow up](https://plus.google.com/+DouglasCrockfordEsq/posts/L5J71M2Kzu5) for more.

The second thing to note is that the new version will start at 2.0-beta.6. This is to distinguish it from the [previous beta](https://jslintnet.codeplex.com/wikipage?title=Announcing JSLint.NET 2.0 Beta) which unfortunately never became stable enough to release.

## Breaking Changes

* The schema in JSLintNet.json required some changes to match up with the new JSLint signature. If you use the JSLint.NET console or Visual Studio tooling, both tools will attempt to upgrade for you, but this is a **one way process**. The new settings file will not be compatible with older versions of JSLint.NET.
* JSLint options have been pruned down to the bare minimum. Options like "ass", "nomen" and "stupid" have been removed altogether, so if there is any reliance on these upgrading will require code changes.
* JSLint now recommends using Array methods for looping rather than traditional `for` loops. There is now an option to tolerate syntax loops.