This tutorial assumes you have followed the [Installation tutorial](https://github.com/osrf/vrx/wiki/tutorials-SystemSetupInstall) to set up your environment.

Source ROS and your workspace built from source:
```bash
$ source /opt/ros/melodic/setup.bash
$ cd ~/vorc_ws
$ source install/setup.bash
```
Remember to source these in every new terminal.

Run the example:
```bash
$ roslaunch vorc_gazebo marina.launch
```

This will launch a Gazebo GUI window similar to this:

![Starting scene](images/startScene.png)

You can zoom in and out with respect to the vehicle by hovering the cursor on the vehicle and scrolling.
To rotate the view with respect to the vehicle, press down Shift on the keyboard, hold the cursor down on the vehicle and drag.
The object the cursor hovers on is the object with respect to which the viewpoint will move.

The shoreline is a coarse approximation of La Spezia, Italy.

![Bird's eye view](images/birdsEye.png)

For an introduction to the Gazebo Graphical User Interface follow [this tutorial](http://gazebosim.org/tutorials?cat=guided_b&tut=guided_b2).
