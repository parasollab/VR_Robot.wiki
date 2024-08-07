You may sometimes want to send data over a ROS topic that does not nicely fit into an existing standard ROS message type. In this case, you can [write your own message definition](https://docs.ros.org/en/humble/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) and add it to the `hri_msgs` package of the `hri_ws` repo where all of the ROS packages needed by this project are stored.

Then, to add these messages to Unity, clone the `hri_ws` repo onto your computer if you don't already have it. Then, open up the `Robotics` tab at the top of the Unity window. Here, you can select the directory where the custom ROS messages are stored (in `your_path/hri_ws/hri_msgs/msg/`) and where you want the generated Unity classes to exist (`Assets/RosMessageTypes/`). Now, build the messages.

To import a custom message type into a Unity C# script, include it like this:

```cs
using RosMessageTypes.Hri;
```

Optionally, replace `Hri` with your package name if using a different package than the one mentioned above.