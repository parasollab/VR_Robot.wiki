To import a new URDF robot into the scene, follow the instructions in the [Unity URDF Importer](https://github.com/Unity-Technologies/URDF-Importer).

To allow the imported robot to be controlled in VR, the Process URDF script must be added to the scene, and its fields must be populated. In this project, this script is a component of the robotSetup object.

Drag the URDF-imported robot from the scene into the URDF Model field.
Drag the Target Prefab and the Robot Options Prefab from the RADER Prefabs folder into the Target field as shown in the image above.
Drag the Affordance Theme from the RADER Prefabs folder into the appropriate field.
Set the Save as Prefab checkbox to true to save the robot as a Prefab in the Prefabs folder if desired.

You may optionally add a gripper to the robot's end effector and/or and object for it to hold.
