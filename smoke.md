#Rendering Smoke and/or Flame effects#
PRMan has the ability to render Blender smoke/fire simulations.  The workflow is similar to rendering smoke in Cycles.<br>
* Create and bake your smoke simulation.  Please note that if you do not bake the simulation (by pressing the 'bake' button in the smoke sim panel) you will not be able to export it.<br>
<i>Note: You can use the 'adaptive domain' option with the smoke sim for PRMan, but the 'smoke high resolution' options do not work and can crash the exporter.
* Select the smoke domain in Blender and apply a PxrVolume shader to it.
* In the node editor, add in a PxrPrimVar node and type in 'density' in the 'name' box.  Leave the type dropdown as 'float'.
* Connect the grey float output of the primvar node to the density float input of the PxrVolume shader.<br><br>
This is all that is needed for a basic render of the smoke in PRMan.  However, you may want to alter the output of the smoke sim (making it more dense or hard edged, for instance).  In this case you can tweak the output of the primvar node, but it is important to understand the different data formats that are being used and how to convert between them.<br><br>
The smoke simulation density is being output by the primvar node as a single floating point number.  All of the nodes that you would use to modify the smoke data (PxrMix, PxrBlend, PxrHSV, PxrGamma) expect a RGB color input.  If you were to hook the float output of the primvar directly into the RGB input of, say a PxrBlend node, the render would not work.  You must first convert the floating point number into a RGB value, and then convert it back to floating point before plugging it into the PxrVolume node.  Here's an example workflow:<br>
