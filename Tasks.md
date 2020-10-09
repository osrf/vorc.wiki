# VORC Example Tasks #

## Initial State ##
After launch, all examples given below should begin with the vessel floating on the water near the shore, as shown:

![Starting scene](images/startScene.png)

Additional course elements will vary from task to task.

## Monitoring Task Status ##

The [vrx_gazebo/Task](https://github.com/osrf/vrx/blob/master/vrx_gazebo/msg/Task.msg) status message includes:

* task state {Initial, Ready, Running, Finished}
* current score
* timing information

Task status is published to `/vorc/task/info` (further details of the API are in the Technical Guide).  We recommend that you monitor the task status during simulation. One way to do this, for example, is to run:

```
rostopic echo /vorc/task/info
```

## Perception Task ##

**Summary**: In this task, the vehicle remains in a fixed location and markers will appear in the field of view (see this [video](https://vimeo.com/321818142) for a demonstration of the expected behavior). The objective is to use perceptive sensors to identify the markers and report their locations.

1. Start the example:
   ```
   roslaunch vorc_gazebo perception_task.launch
   ```
1. View the camera feeds from the front of the WAM-V:
   ```
   roslaunch vorc_gazebo rviz.launch
   ```
1. Trials will begin. Identify the type and location of the markers that appear during each trial.
1. Publish landmark identification and localization solutions as a [geographic_msgs/GeoPoseStamped](http://docs.ros.org/api/geographic_msgs/html/msg/GeoPoseStamped.html) message to the `/vorc/perception/landmark` topic:
   ```
   rostopic pub -1 /vorc/perception/landmark geographic_msgs/GeoPoseStamped '{header: {stamp: now, frame_id: "red_mark"}, pose: {position: {latitude: 21.30996, longitude: -157.8901, altitude: 0.0}}}'
   ```
1. Submission criteria:
    * Each trial will last for 5 seconds.
    * Solutions must be submitted before the end of the trial.
    * Only the first submission for each trial will be considered.
1. For further details, refer to the [perception scoring plugin](https://github.com/osrf/vorc/blob/master/vorc_gazebo/include/vorc_gazebo/perception_scoring_plugin.hh).
