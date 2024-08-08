Feature Expansive Reward Learning (FERL) is a learning-based trajectory planning method. It initially plans a trajectory and then learns from any human corrections that are made during the execution of the trajectory. After input is provided, if its current model does not explain why the human provided the given feedback, it will ask the human to provide more feedback.

To understand the method, read [the FERL paper](https://arxiv.org/abs/2006.13208).

The `FERL.cs` script provides the user interface for the method but does not plan the trajectory. The trajectory planning is done on another computer running a ROS node.

This script listens to a ROS topic for additional feedback to be requested, then shows a popup requesting the user to provide said feedback. When the user is finished, they click a button on the popup to close it and send a ROS message to indicate to the planner to replan.

This script should be added as a component to an empty game object in the scene.