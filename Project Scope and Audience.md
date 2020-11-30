## Audience

You do not need to be an AutoPkg expert to use Recipe Robot. Quite the opposite — Recipe Robot makes it so that people who aren't intimately familiar with AutoPkg can create conventions-compliant recipes, and even share those recipes with the AutoPkg community.

However, it does help to be familiar with the basics of AutoPkg in order to evaluate whether Recipe Robot's output is what you expect. You may need to tweak the generated recipes slightly in order to achieve the desired outcome. For example, you may need to add a description for software in Munki and JSS recipes.

## Types of apps supported

Recipe Robot's core mission is to ease the process of creating AutoPkg recipes for "simple" Mac apps.

What does "simple" mean? In general, publicly-downloadable apps distributed as a zip archive or disk image are good candidates.

Recipe Robot makes a best effort to create AutoPkg recipes for more complex Mac software, but is _not_ guaranteed to work with the following:

- Command line software
- Plugins, extensions, or other software that doesn't have an app bundle
- Software that includes multiple apps as part of a suite of tools
- Apps requiring special handling to download (e.g. download page that requires a web login)
- Apps that use non-standard installation methods (e.g. an installation app)

## Recipe sets

Additionally, Recipe Robot is designed to build self-contained recipe "sets." It can't, for example, see that there's a download recipe already available for an app and build a munki recipe that uses the download recipe as a parent. It needs to build the whole chain itself.

That, together with my strong desire to avoid duplicate recipes in public repos, is why Recipe Robot doesn't work by default with apps that already have AutoPkg recipes.
