How to use this software
========================
Installing
----------
1. Install ROS indigo or hydro and catkin_tools.
2. Clone this repo with a branch according to the bot and change into it.
3. If you want to use a non-default branch, change now (`git checkout origin/branch`)
4. Run `git submodule init`, then `git submodule update --remote`
5. Run `catkin init` and then `catkin build`
6. Source the `env.sh` (or source `env.sh install` for install config)
7. Run `roslaunch launch/launchfile.launch`

Updating
--------
1. Update the launch files: `git pull`
2. Update the source files: `git submodule update --remote`
3. Build the updated files: `catkin build`

Developing
==========

Editing Code
------------
Each folder in the src directory is its own repo, and git can be run normally from there. Committed changes go back to the relevant repo, but you cannot commit all changes back from the root directory. Instead, run `git submodule status` to see where changes need to be committed.

What goes into VCS?
-------------------
Everything but builds, ide config, and log files. The .gitignore should help figure that out. If you start a new project, start a new repo with it.

How to add a submodule
----------------------
The easiest way is to have an existing repo somewhere (be it a fork or a new repo on Github), and tell git to track it with `git submodule add -b master http://github.com/yochan-lab/repo.git src/repo`. 

If you have used `catkin create pkg` or have local sources, move them into another folder, create the submodule as in the previous, and then copy the changes (or push to the repo and pull them back down). 

Long story short: when pushed to remote, the src folder should not have any subfolders, just links to other repositories.

Coding Standards:
=================
It is important that another student can pick up your code and start writing it where you left off. To that end, a few guidelines:

Readme
------
1. Always have a README file, even a brief one.
2. Document any dependencies in both the .CmakeLists file and the README file. 
3. If your program takes arguments, the -h (--help) option should list them. If you're using python's argparse, it does this for you. Copy the output to the README file.
4. Put any ROS topics and parameters in there too.

Style
-----
Python uses 2.7 and follows PEP8. Pycharm can lint it automatically, or you can use flake8. If you want to make it forward-compatible (2to3 and the six library are good starts), indicate such in the README file, so that future maintainers can keep it compliant. Maximum line length is 80.

C files are noted with a .c extension (.h for headers). Brackets go on the same line, maximum line length is 80, and use common sense for the rest.

C++ files are noted with a .cpp extension (.h for headers). Brackets go on the same line, maximum line length is 80, and use common sense for the rest.
