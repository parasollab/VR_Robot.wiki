# SetupUI Script

The `SetupUI.cs` script manages the visual user interface. This consists of several menus that the user interacts with. These menus are currently:
* Robot Options: Lets the user select and manually adjust a joint angle as well as start and stop (and publish) a joint trajectory.
* Query Setup: Lets the user set the query start or goal to the current configuration and publish the query to ROS.
* Mirror Mode: Lets the user start or stop setting the configuration of the robot by subscribing to a ROS topic as well as start or stop publishing the virtual robot state.

Changing these menus can be done by editing their corresponding prefabs.

The setup parameters are funneled from the urdfParser script and should be set there.