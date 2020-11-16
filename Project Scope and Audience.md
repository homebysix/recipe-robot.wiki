# Project Scope and Audience

## Project Scope

Recipe Robot's core mission is to ease the process of creating AutoPkg recipes for "simple" Mac apps. Among other factors, this covers:

- Apps distributed in a "drag and drop" disk image.
- Apps distributed in a zip file.
- Apps distributed in a pkg installer file.
- Apps with a public download method (e.g. Sparkle feed or download URL).

Recipe Robot makes a best effort to create AutoPkg recipes for more complex Mac software, but is _not_ guaranteed to work with the following:

- Command line software.
- Plugins, extensions, or other software that doesn't have an app bundle.
- Software that includes multiple apps as part of a suite of tools.
- Apps requiring special handling to download (e.g. download page that requires a web login).
- Apps that use non-standard installation methods (e.g. an installation app).


## Audience

You do not need to be an AutoPkg expert to use Recipe Robot. Quite the opposite — Recipe Robot makes it so that people who aren't intimately familiar with AutoPkg can create conventions-compliant recipes, and even share those recipes with the AutoPkg community.

However, it does help to be familiar with the basics of AutoPkg in order to evaluate whether Recipe Robot's output is what you expect. You may need to tweak the generated recipes slightly in order to achieve the desired outcome. For example, you may need to add a description for software in Munki and JSS recipes.
