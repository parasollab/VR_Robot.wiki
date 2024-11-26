# SetupUI Script

The `SetupUI.cs` script manages the visual user interface. This consists of several menus that the user interacts with. These menus are currently:
* Robot Options: Allows the user to select and manually adjust a joint angle, record, plot, and publish a joint trajectory, set a home position, and return to the saved home position.

![image](https://github.com/user-attachments/assets/b686f67d-8367-4515-9335-960577d6ab40)

* Query Setup: Lets the user set the query start or goal to the current configuration and publish the query to ROS.

![image](https://github.com/user-attachments/assets/544b1f50-4642-4a26-94ab-b3150904b167)

* Mirror Mode: Lets the user start or stop setting the configuration of the robot by subscribing to a ROS topic as well as start or stop publishing the virtual robot state.

![image](https://github.com/user-attachments/assets/387e5c9b-6fac-411f-8a65-dd7eab35e1be)


Changing these menus can be done by editing their corresponding prefabs.

The setup parameters are funneled from the urdfParser script and should be set there.