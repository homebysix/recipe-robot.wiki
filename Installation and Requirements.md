## Requirements

The native Recipe Robot app requires macOS 10.13 or higher, but the Python script should work on previous versions of macOS.

You also need [AutoPkg](https://github.com/autopkg/autopkg/releases/latest) 2.0.2 or later installed, which includes the version of Python 3 Recipe Robot depends on.

If you're still using AutoPkg 1.4.1 or earlier, use Recipe Robot 1.2.1. (But please consider upgrading to AutoPkg 2.x and Recipe Robot 2.x.)

## Mac App Installation

1. Download the desired release from the GitHub [releases page](https://github.com/homebysix/recipe-robot/releases).
1. Mount the disk image.
1. Drag Recipe Robot into the Applications folder shortcut.

    ![](images/installation.png)

## Adding Python Script to Your PATH

If you prefer using Recipe Robot's [command line tool](Python-Script-Usage) instead of its [Mac app](Mac-App-Usage), you may find it useful to add the tool into your shell PATH. You can use this Terminal command to do that, after installing the Recipe Robot app:

    [[ -d /usr/local/bin ]] || mkdir -p /usr/local/bin
    ln -s /Applications/Recipe\ Robot.app/Contents/Resources/scripts/recipe-robot /usr/local/bin/recipe-robot

## Cloning the Recipe Robot repo

Alternatively, you may prefer to use a development version of Recipe Robot to get the latest in-progress features, or to contribute to the project. If you already have Git installed, here's how to do that.

First, change to the directory where you'd like to store the Recipe Robot repository:

    cd ~/Developer

Then, clone the repository:

    git clone ssh://git@github.com/homebysix/recipe-robot.git

Switch to whichever development branch you wish to use:

    cd recipe-robot
    git checkout origin/dev

Finally, add the Python Script to your PATH:

    ln -s /Users/yourname/Developer/recipe-robot/scripts/recipe-robot /usr/local/bin/recipe-robot

See the [[Development]] page for more information on contributing to the project.
