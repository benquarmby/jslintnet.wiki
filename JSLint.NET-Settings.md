All of the tools associated with JSLint.NET can be configured using a JSLintNet.json settings file. Using this file is completely optional, as are each of the individual settings.

## Settings Table

The table below explains the available options, their defaults and and which tools they're applicable to:

<table>
    <tr>
        <th><sub>Option</sub></th>
        <th><sub>Type</sub></th>
        <th><sub>Default</sub></th>
        <th><sub>Description</sub></th>
        <th><sub>Visual Studio</sub></th>
        <th><sub>Console</sub></th>
        <th><sub>MSBuild</sub></th>
    </tr>
    <tr>
        <td><sub>options</sub></td>
        <td><sub>Object</sub></td>
        <td><sub>empty</sub></td>
        <td><sub>A dictionary of switches for JSLint. See the <a href="http://www.jslint.com/help.html">JSLint website</a> for the full list.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>globalVariables</sub></td>
        <td><sub>String[]</sub></td>
        <td><sub>empty</sub></td>
        <td><sub>A list of known global variables to pass to JSLint.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>ignore</sub></td>
        <td><sub>String[]</sub></td>
        <td><sub>empty</sub></td>
        <td><sub>An array of files or folders to be ignored relative to the current path.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>errorLimit</sub></td>
        <td><sub>Number</sub></td>
        <td><sub>1000</sub></td>
        <td><sub>The maximum total error limit before JSLint.NET will quit.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>fileLimit</sub></td>
        <td><sub>Number</sub></td>
        <td><sub>1000</sub></td>
        <td><sub>The maximum total files scanned before JSLint.NET will quit.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>output</sub></td>
        <td><sub>String</sub></td>
        <td><sub>Error</sub></td>
        <td><sub>Tells JSLint.NET how to output errors. Valid entries are "Error", "Warning" and "Message".</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub></sub></td>
        <td><sub>Yes</sub></td>
    </tr>
    <tr>
        <td><sub>runOnSave</sub></td>
        <td><sub>Boolean</sub></td>
        <td><sub>false</sub></td>
        <td><sub>True if a lintable file should be scanned for errors when it is saved.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub></sub></td>
        <td><sub></sub></td>
    </tr>
    <tr>
        <td><sub>runOnBuild</sub></td>
        <td><sub>Boolean</sub></td>
        <td><sub>false</sub></td>
        <td><sub>True if all lintable files should be scanned when the associated project is built.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub></sub></td>
        <td><sub>N/A - Always on</sub></td>
    </tr>
    <tr>
        <td><sub>cancelBuild</sub></td>
        <td><sub>Boolean</sub></td>
        <td><sub>false</sub></td>
        <td><sub>True if the build should be cancelled if any errors are found. Only applies when runOnBuild is true.</sub></td>
        <td><sub>Yes</sub></td>
        <td><sub></sub></td>
        <td><sub>N/A - Depends on output</sub></td>
    </tr>
</table>


## Example

```JavaScript
{
    "options": {
        "browser": true
    },
    "globalVariables": [
        "require",
        "define"
    ],
    "ignore": [
        "\\libraries\\",
        "app-min.js"
    ],
    "output": "Warning",
    "runOnSave": true,
    "runOnBuild": true,
    "cancelBuild": true
}
```

## Build Configuration

As of JSLint.NET 1.5.0, every setting in JSLintNet.json can be overridden for specific build configurations. This allows JSLint validation and error reporting to be easily customized for different builds.

The most common use case is switching from Warning output in Debug mode to Error output in Release mode. However every setting can be changed, from adding ignore rules to changing JSLint options like the `devel` flag.

This is achieved by creating JSON files with the naming convention:

> `JSLintNet.[CONFIG].json`

Where `CONFIG` matches a build configuration name. For most projects this will mean **Debug** and **Release** versions can be used:

> `JSLintNet.Debug.json`

> `JSLintNet.Release.json`

This is quite similar to the way Web.config, Web.Debug.config and Web.Release.config work in an ASP.NET project. However, rather than performing XML transformation, JSLint.NET performs a merge. JSLint.NET will always prefer the build configuration specific version of a property if it exists, with the exception of lists (like ignore) which will have the unique values merged.

## Using with Visual Studio

The simplest way to configure JSLint.NET for Visual Studio is to use the settings dialog. From the context menu of any project, select "JSLint.NET Project Settings..." to add or edit a JSLintNet.json file.

To share a single settings file among all projects in a solution, create JSLintNet.json at the solution level then "Add as Link" to the root of each child project. Remember though that the ignore list will be relative to the root of each project, not the solution.