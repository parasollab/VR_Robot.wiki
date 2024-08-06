# URDF Parser Script

The `urdfParser.cs` script stores the virtual robot being used. It processes the virtual robot by removing articulation bodies which can hinder the functionality of the robot. It interfaces with the user interface and populates the necessary fields for that.

The parameters are:
* The URDF model of the robot being used (drag the robot from the scene).
* The prefab for the end-effector marker.
* The Query UI menu prefab.
* The Robot Options menu prefab.
* The Mirror Options menu prefab.
* The affordance theme datum that controls the colors of the joints when selected.
* The ROS connection object (leave empty).
* The joint query topic that the start and goal will be published to.
* The joint trajectory topic that recordings will be published to.
* The joint state topic that will be subscribed to for mirroring another robot or following a trajectory.
* The joint state topic that the virtual robot state will be published to.
* An option to save the produced robot model as a prefab.

This script should be attached as a component to an empty game object in the scene.