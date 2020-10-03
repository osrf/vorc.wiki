This tutorial assumes you have followed the [Installation tutorial](https://github.com/osrf/vorc/wiki/Installation-on-Host) to set up your environment.

# To launch the world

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

# To teleoperate the robot

## Option 1: rostopic pub

We can use the `rostopic pub` utility to publish individual messages:
```
rostopic pub --once /cora/thrusters/right_thrust_cmd std_msgs/Float32 "data: 1.0"
```

This will publish one message and cause the robot to rotate about the z-axis. The command will time out after a predetermined amount of time (the default is 1.0 s, but can be changed in the [thruster_config.xacro](https://github.com/osrf/vorc/blob/master/cora_description/urdf/thruster_config.xacro) SDF file).

## Option 2: keyboard

We use the [teleop_twist_keyboard](http://wiki.ros.org/teleop_twist_keyboard) package, along with a custom [twist2thrust.py]( https://github.com/osrf/vrx/blob/master/vrx_gazebo/nodes/twist2thrust.py) node to convert the Twist messages to two Float32 messages for the left and right thrusters. Forward velocity (twist.linear.x) is mapped to axial thrust (right+left) and rotational velocity (twist.linear.z) is mapped to differential thrust (usvdrive.right-usvdrive.left).

Be sure to specify the namespace to `cora` when you launch the keyboard control:
```
roslaunch vrx_gazebo usv_keydrive.launch namespace:=cora
```

The control is identical to VRX. See the VRX [Keydrive Details](https://github.com/osrf/vrx/wiki/tutorials-keydrive_details) page for the details of how keyboard teleop is set up.

## Option 3: joystick

We use the [joy](http://wiki.ros.org/joy) and [joy_teleop](http://wiki.ros.org/joy_teleop) packages, along with a custom [twist2thrust.py]( https://github.com/osrf/vrx/blob/master/vrx_gazebo/nodes/twist2thrust.py) node to convert Twist messages from the standard teleop to two Float32 messages for the thruster plugin.

You can launch [usv_joydrive.launch](https://github.com/osrf/vorc/blob/master/vrx_gazebo/launch/usv_joydrive.launch) in another terminal for joystick control:
```
roslaunch vrx_gazebo usv_joydrive.launch namespace:=cora
```

Equivalently, you can launch the Marina environment with joystick enabled:
```bash
$ roslaunch vorc_gazebo marina.launch joy:=true
```

For the default configuration, the left stick up/down axis (axis 1) is mapped to the left thruster and the right stick up/down axis (axis 3) is mapped to the right thruster. Therefore, pushing both sticks forward should drive the robot forward.

If you are using the Logitech F310 with the default configuration, make sure the [Mode light](http://support.logitech.com/en_my/article/21691?product=a0qi00000069ueWAAQ) is unlit.

If you are using a different input device compatible with the joy package, you can edit the [diffdrive.yaml](https://github.com/osrf/vrx/blob/master/vrx_gazebo/config/diffdrive.yaml) configuration file so that the pertinent axis of your device are used.