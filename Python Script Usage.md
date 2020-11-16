Recipe Robot's Mac app is designed to be easy to use, but it's the command-line Python script that contains the real horsepower. To use it:

1. Install the [latest version](https://github.com/homebysix/recipe-robot/releases/latest) of Recipe Robot in your Applications folder.

2. Open Terminal and create a symlink in your path:

    ```
    [[ -d /usr/local/bin ]] || mkdir -p /usr/local/bin
    ln -s /Applications/Recipe\ Robot.app/Contents/Resources/scripts/recipe-robot /usr/local/bin/recipe-robot
    ```

3. Now you can run Recipe Robot anytime:

    ```
    recipe-robot --verbose <input>
    ```

For `<input>`, you can use one of several types of information:

- The path to a Mac app.
- The path to a zip, dmg, or pkg installer for a Mac app.
- The URL to an app's Sparkle feed.
- The direct download URL for an app (which usually ends with .zip or .dmg).
- The GitHub, BitBucket, or SourceForge project URL for an app.

The first time Recipe Robot runs, you'll be prompted for some information. On subsequent runs, you can use the `--config` argument to force this prompt to return.

Here's what the Recipe Robot command-line script looks like in action. The command I used was: `/Applications/Recipe\ Robot.app/Contents/Resources/scripts/recipe-robot --verbose /Applications/Mountee.app`

![Demo of Recipe Robot script](images/mountee-script-demo.gif)

This animation hasn't been sped up. Recipe Robot really is that fast! Most of the time, the longest part of the process is the app download, which will depend on your individual internet connection speed.

I always use `--verbose` mode. It's fun to see the details, and it proves very useful for troubleshooting.
