**The IllinoisNet wifi network will not allow you to connect to ROS. Use a different wifi network such as IllinoisNet_Guest or the lab router network.** Both the headset and the ROS computer will need to be on the same network.

Follow the instructions in the [hri_ws readme](https://github.com/parasollab/hri_ws) to set up the ROS connection on the computer that will run the ROS nodes.

On the Unity side, configure the ROS settings by opening up the `Robotics` tab on the top of the screen. Then, make sure ROS2 is selected instead of ROS1 and enter the IP address of the computer running ROS.

Note that a ROSConnection script exists, but you should not use this to set up the connection. Doing so may even lead to problems connecting in the future if your ROS IP address changes. There's no need to touch this script, just do everything from the `Robotics` tab.