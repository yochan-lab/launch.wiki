Using an IDE
============

IDEs are awesome, when they work. For ROS, that means rarely, but we've figured out how to get our favorites to work. 

JetBrains Pycharm
-----------------
Pycharm is really nice to work with and free for students, but since ROS stores its libraries in non-default locations, these need to be added to your project.

There is a limitation that a given source folder can only be added to one open project. To circumvent this, create a `rosdummy` project in some arbitrary location. Once there, go to `Settings>Project Structure` and add the following directories:
 - `/opt/ros/DISTNAME/lib/python2.7/dist-packages` (for common files)
 - `WS_LOCATION/install/lib/python2.7/dist-packages` (for installed msg/srv files) OR
 - `WS_LOCATION/devel/lib/python2.7/dist-packages` (for development msg/srv files)

Any projects you work on should just reference the `rosdummy` package as a dependency, and autocomplete/source finding should work fine. 

To run projects directly from Pycharm, edit the run configuration's environment variables to match your shell's.