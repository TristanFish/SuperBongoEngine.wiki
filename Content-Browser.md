# Content Browser
The content browser is the most familiar user interface that SuperBongoEngine incorporated. It allows users to search through the project's resources directory, create game objects, drag save files into a scene to dynamically instantiate them, delete objects and drag meshes into an objects mesh renderer component slot. 

<img src="https://github.com/TristanFish/SuperBongoEngine/blob/master/Media/ContentBrowser.JPG" width="238" height="226">
<img src="https://github.com/TristanFish/SuperBongoEngine/blob/master/Media/ContentBrowserAddObject.JPG" width="238" height="226">

## Usability Breakdown
| Name          | Location      | Function  |
| ------------- |:-------------:|:-------------:|
| Double Click  | Any folder |Change's the directory of the content browser to the new chosen one|
| Current Directory   | Bar above the current folders/files  |  if in a nested directory it allows the user to navigate to the directory before the current one |
| Right Click[Blank Space]  | Any blank space |Display's a menu that allows the user's to instantiate object's in the current directory|
| Right Click[Save File]   | Any non-folder |  Give's the option to delete |
