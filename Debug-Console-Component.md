It is possible to print debugging statements to a screen inside of VR. This is particularly useful for those who use macs and cannot see these print statements otherwise. There is an [open source debug console asset](https://github.com/LudicWorlds/unity-debug-panel) that has been imported and exists within this project (so no need to import it yourself). It can be activated or deactivated to show or hide it from the scene using the check mark at the top left of the inspector panel when selected (next to the object name).

To print messages so that they appear on this screen, use statements like this in your scripts:

```cs
Debug.Log("Your message here");
```

Note that while in VR you cannot write your own commands to the terminal, it is read-only and cannot scroll so use the space wisely.