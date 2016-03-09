#Introduction
<b><i>OSL support in PRMan for Blender </b></i><br><br>

Pixar's Renderman supports using the OSL shading language to create many unique and powerful shading nodes. As such PRMan for Blender allows the user to use OSL to create pattern type nodes for use in Renderman shading networks.<br><br>

<b><i>Using OSL nodes</b></i><br><br>

To use OSL nodes in PRMan for Blender do the following.<br>
1. Add a new material to the object of your choice.<br>
2. Make a PxrOSL node in the Node view.<br>
3. Locate your OSL file that you want to use.<br>
4. If the OSL file is in Blender's text editor use the internal option. Otherwise use the external location option and browse to it.<br>
5. Press the refresh node button. This will compile your OSL script and determine what inputs and outputs you need.<br>
6. Use the node in your shading graph.<br><br><br>

<b><i>Limitations</b></i><br><br>
OSL support in Renderman does not include closures. Blender may compile your script and give you a closure type node but it will not work!! You have been warned.<br>
If you run into a problem and your node does not compile, look in Blender's console for detailed error information.<br>
Anything related to your script will be prefixed with OSL INFO:.<br><br>

Please report any errors to the bug tracker.