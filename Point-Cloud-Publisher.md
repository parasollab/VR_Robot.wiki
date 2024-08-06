# Point Cloud Publisher Script

The point cloud publisher samples [point clouds](https://en.wikipedia.org/wiki/Point_cloud) from each of the obstacles in the virtual environment and periodically publishes them to a ROS topic.

**To be detected as obstacles, game objects must be marked with the appropriate tag.**

The script takes several parameters:
* The topic name on which to publish the point cloud data (typically `/point_cloud`).
* The spatial sampling resolution (smaller is more detailed, but takes longer).
* The tags to include (typically `obstacle`, but add as many as needed).

Currently, this assumes a static environment and will cache the point cloud after it is initially computed.

This script should be added as a component to an empty game object in the scene.