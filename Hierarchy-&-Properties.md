
# Hierarchy 

This is the World Hierarchy/Outliner. It displays all of the gameobjects currently active in our scene. The box above all the gameobjects allows users to search for any object that may be out of view. Users are also able to parent objects by dragging an item from the list onto another, doing so will affect the child gameobjects when the parent is moved in the editor.   

<img src="https://github.com/TristanFish/SuperBongoEngine/blob/master/Media/ObjectHierarchy.JPG" width="278" height="228">

## Usability Breakdown
| Name          | Location      | Function  |
| ------------- |:-------------:|:-------------:|
| Drag & Drop  | Entirety of hierarchy | Drag & Drop object names onto each other to parent the corresponding gameobject|
| Right Click Name   | Entirety of hierarchy |  Allows you to delete or unparent an object depending on its state |
| Search Bar    | Running along the top of the hierarchy   |  Allows you to search for a specific object name    |

# Properties

This is the object properties panel. The properties panel displays the selected objects transform and Entity Component-based component information. All of the variables exposed are editable by double-clicking and writing in your desired value. All components are also able to be disabled/enabled if a user needs to test without that component. The standard Mesh Renderer component allows users to switch out what mesh it is using at runtime by looking in the [Content Browser](https://github.com/TristanFish/SuperBongoEngine/wiki/Content-Browser) for an object with the .obj file extension, then dragging it on to the blank texture under the 'Loaded Mesh' section. 


<img src="https://github.com/TristanFish/SuperBongoEngine/blob/master/Media/Properties.JPG" width="280" height="311">

## Usability Breakdown
| Name          | Location      | Function  |
| ------------- |:-------------:|:-------------:|
| Change Vectors  | Anywhere that X, Y,Z are displayed | Double click the boxes besides X, Y, or Z and input a new value or left click and drag left/right |
| Componenent Active State | Beside the name of each component |  Click on the button labeled 'active' or 'inactive' to toggle |
| Drop Asset | Under any component that displays a large box with empty texture |  Allows you to drop an asset from the [Content Browser](https://github.com/TristanFish/SuperBongoEngine/wiki/Content-Browser) onto it    |
 | Collapse Component | Arrow beside each component | Collapse's a component editable information   |