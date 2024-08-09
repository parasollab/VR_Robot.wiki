Feature Expansive Reward Learning (FERL) is a learning-based trajectory planning method. It initially plans a trajectory and then learns from any human corrections that are made during the execution of the trajectory. After input is provided, if its current model does not explain why the human provided the given feedback, it will ask the human to provide more feedback.

To understand the method, read [the FERL paper](https://arxiv.org/abs/2006.13208).

The `FERL.cs` script provides the user interface for the method but does not plan the trajectory. The trajectory planning is done on another computer running a ROS node.

This script listens to a ROS topic for additional feedback to be requested, then shows a popup requesting the user to provide said feedback. When the user is finished, they click a button on the popup to close it and send a ROS message to indicate to the planner to replan.

This script should be added as a component to an empty game object in the scene.

The flow of events is:

1. The user inputs a start and goal and begins planning by pressing the corresponding buttons.
2. The user should start mirroring to allow the trajectory to be executed.
3. (Done on an external ROS node) The planner finds and returns a trajectory by publishing joint states.
4. As the trajectory is executing, the user stops mirror mode by pressing the button to provide input.
5. The user presses the record trajectory button to record their input.
6. The user moves the robot as they desire.
7. The user presses the button to stop recording and send the recorded trajectory.
8. (Done on an external ROS node) The planner learns from the provided input and may ask for more feedback by publishing a message.
9. If more feedback is requested, at least one feature trace should be provided by recording a trajectory as above. Then, press the button on the popup to finish providing feedback and continue planning. Now, restart mirroring.

This feedback loop continues until the goal is reached, at which time another query could be started.