# Common usage plan
PartDesign.
1. Create robot parts with body and LCS (local coordinate system) of joint places. 

OVERCROSS
1. Create Robot 
1. Create Links and Joints. 
**Tip:** enable "show all" in links properties and fill Label and Label2 (Label 2 used as name of link in joint and as fixed_frame in RViz if link is root).
Create Collisions based on tool - bounded box (or sphere, cylinder) of Real object wrapped by Part (Std_Part) (name part like - collision_element_name). 
1. Fill Links properties: Real, Visual, Collision
**Tip:** Real and Visual can be same object.
1. Fill joints with links (parent, child)
1. Do "Set placement" of "Mounted placement" of child link (optional).
1. Do "Set placement" of joint.  
1. Choose material of whole robot or individual links
1. Use mass and inertia auto calculation tool
1. Export URDF (it will create ROS 2 package with launchers for RViz and Gazebo). 

You can see an example of made project by using robot_5r from [Example](https://github.com/galou/freecad.cross/wiki/Command-SetPlacement#example)

# "Set placement" tool.
### Upstream docs
[Command-SetPlacement](https://github.com/galou/freecad.cross/wiki/Command-SetPlacement) - should to read and also my tips below.

It is better to use centered bodies (parent (where link must be connected to his parent link) LCS at 0.0 coordinate of axis).
Using of not centered links forces you to use "Set mounted placement of child link", it is ok but more actions.

Also is better to use same direction of LCS for links.
Using of diffent direction LCS can confuse you then you will use "Set Placement" tool becuse you will need to search correct combination of selection (child-parent link, child-parent LCS, etc). Inertia attachment type with same direction works well for me.

This tips will let you do less actions of setting Set placement of Joints, links.

## Worked ways to use "Set Placement" tool:
## 1 way
### Set mounted placement of child link.
Select: child link, parent link, parent LCS of child link (where child must be connected to parent link)). Click to Set Placement tool. Your Mounted placement will setted to your LCS. It is needed to positioning joint inside child link.
If you use centered links with parent LCS at 0.0 coordinate of axis and correct orientation angle of body at modeling stage this step no need.

### Set joint placement.
Select: join, parent LCS of parent link, child LCS of parent link (where parent must be connected to child link). Click to Set placement tool.

## 2 way
### Set mounted placement of child link.
Same as in firts way.

### Set joint placement.
Select: join, parent LCS of child link, child LCS of parent link (where parent must be connected to child link). Click to Set placement tool.

### Set mounted placement of parent link.
Select: parent link, child link, parent LCS of child link (where is child must be connected to parent link)). Click to Set Placement tool.
This step may be not necessary if child link is centered and corrent oriented.

How you can see first way is shorter.

# Rules of making correct collisions:

1. Collision object must be built from origin object of Visual (or Real) not from link of Visual (or Real) .
1. Collision object must be wraped by Part and therefore collsion link should targets to Part. Direct linking to collision object lead generating wrong placement of collision.

Like this.
![Correct collision making](https://github.com/drfenixion/freecad.cross/assets/13005708/9aaf0815-e35a-4277-bca9-0cd75bedea49)


**Tip:** you can enable or disable display of generated collisions in FreeCAD by changing "Show Collisions" option in Robot element (disabled by default). After linking collisions enable "Show Collisions" for checking correctness of collisions in FreeCAD.

If you clear Collision property of Link and want to see what collision link also deleted turn off/turn on "Show Collisions" of Robot. It will deleted and recreated collision links by filled Collision properties (just for visual control).

# Auto calculation mass and inertia
1. Choose material of whole robot or individual link by tool - "Set material to whole robot or link".
1. Press tool - "Calculate mass and inertia". 

It is all you need to do for calculating mass and inertia.

**Tip:**: Setted inertia can be very small and you will not see it in link properties (because of limit on the number of decimal places), but you must see mass after successed inertia calculation. Also command will throw red messages if something wend wrong.