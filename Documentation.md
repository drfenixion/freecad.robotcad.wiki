# Common usage plan

### PartDesign
1. Create robot Parts (Std_Part) with body (PartDesign_Body) and LCS (local coordinate system) of joint places. 
Like this - ![parts](https://github.com/drfenixion/freecad.overcross/assets/13005708/cbf7a522-05da-4fb1-9b06-86da7d7d15ce)


### OVERCROSS
1. Create Robot 
1. Create Links and Joints. 
**Tip:** enable "show all" in links properties and fill Label and Label2 (Label 2 used as name of link in joint and as fixed_frame in RViz if link is root).
1. Create Collisions based on tool - bounded box (or sphere, cylinder) of Real object wrapped by Part (Std_Part) (name of part is like - collision_element_name). 
1. Fill Links properties: Real, Visual, Collision
**Tip:** Real and Visual can be same object.
1. Fill Joints with Links (parent, child)
1. Do "Set placement" of "Mounted placement" of link (optional). This is necessary if the zero coordinate of the object is not at the junction position or necessary to correct orientation of link.
1. Do "Set placement" of "Origin" of joint.  
1. Choose material of whole robot or individual links
1. Use mass and inertia auto calculation tool. **Tip:** Do it before export (because project changes can influence to inertia).
1. Export URDF (it will create ROS 2 package with launchers for RViz and Gazebo). 

You can see an example of made project by using robot_5r from [Example](https://github.com/galou/freecad.cross/wiki/Command-SetPlacement#example)

# "Set placement - as system" tool.
### Upstream docs
[Command-SetPlacement](https://github.com/galou/freecad.cross/wiki/Command-SetPlacement) - docs of old "Set Placement" (deprecated) tool. New tool "Set placement - as system" works in a similar way but without any drawbacks.

### Tips:
Usage of face as reference for LCS - "Inertia" attachment type can help in some cases where need to place LCS on face.

### **Set MountedPlacement of link**.
The MountedPlacement is used to bring the shapes that constitute the link to the correct position. This placement is the transform from the origin of the shape to the location of the joint that is parent of this link.

You can directly change MountedPlacement of links (click to ellipsis at property, change and click to apply).

Automatic way of setting MountedPlacement of link by **"Set placement - as system"** tool.

Select (with pressed Ctrl): 
1. link, 
1. LCS (source) (point where joint must be connect to this link, orientation of LCS will be orientation of this link relative to joint), 
1. joint or any object
1. Click to **"Set placement - as system"** tool.

Source LCS will be moved to position and orientation of the joint or any other selected object. 

[setting the mountedplacement property of links](https://github.com/galou/freecad.cross/wiki/Command-SetPlacement#setting-the-mountedplacement-property-of-links)

### **Set Origin of join**
The Origin property of the joint, which will then be the origin tag of the export URDF. Origin is transform from parent link.

You can directly change Origin of joints (click to ellipsis at property, change and click to apply).

Automatic way of setting Origin of joint by **"Set placement - as system"** tool.

Select (with pressed Ctrl):
1. joint,
1. select LCS (source) in child Link,
1. select LCS (target) anywhere (f.e. in parent link).
1. Click to **"Set placement - as system"** tool.

Source LCS and related joint will be moved to position and orientation of target LCS. 

# Rules of making correct collisions:

1. Collision object must be built from origin object of Real not from link of Real.
1. Placement of collision object must not be changed. OVERCROSS will create collision link with correct placement if you enable - "Show Collision" of robot.
1. Collision object must be wraped by Part and therefore collision link should targets to Part. Direct linking to collision object lead to generating wrong placement of collision.

Like this.
![Correct collision making](https://github.com/drfenixion/freecad.cross/assets/13005708/9aaf0815-e35a-4277-bca9-0cd75bedea49)


**Tip:** you can enable or disable display of generated collisions in FreeCAD by changing "Show Collisions" option in Robot element (disabled by default). After linking collisions enable "Show Collisions" for checking correctness of collisions in FreeCAD.

If you clear Collision property of Link and want to see what collision link also deleted turn off/turn on "Show Collisions" of Robot. It will deleted and recreated collision links by filling Collision properties (for visual control).

# Auto calculation mass and inertia
1. Choose material of whole robot or individual link by tool - "Set material to whole robot or link".
1. Press tool - "Calculate mass and inertia". 

It is all you need to do for calculating mass and inertia.

**Tip:**: Setted inertia can be very small and you will not see it in link properties (because of limit on the number of decimal places), but you must see mass after successed inertia calculation. Also command will throw red messages if something wend wrong.

# Big instruction with a lot of screenshots about making 4 wheels robot (russian language)
Although the screenshots highlight the places where you need to click.

[OVERCROSS - инструкция - по шагам до ROS 2 пакета.](https://vk.com/@-219386643-overcross-robot-po-shagam-do-ros-2-paketa-mnogo-skrinshoto)