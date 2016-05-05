#Introduction#
AOV (arbitrary output variable) and LPE (light path expression) features are some of the more powerful ones found in PRMan.<br><br>
## What is an AOV?<br>
When PRMan renders a 3D scene, it will output a 2D image with all the lights and objects present.  However, behind the scenes, PRMan is collecting all kinds of data about the scene as it renders.  Things like where objects are located, how their normals appear, what light paths are doing at each bounce and what objects are being hit by them.  AOV's allow a user to access a subset of that extra information and output it in a file.  These files can then be used in a compositing application, and might drive everything from a slight tweak to something like relighting the entire image.<br><br>
## What is an LPE?<br>
An LPE is a particular type of AOV that allows you to isolate specific light ray types and objects in your scene.  You can use this feature to, say, isolate all the specular reflection events on an sphere for later tweaking.<br><br>
## Great!  So what are the downsides?<br>
Exporting AOV's takes extra memory and can slow down the render a bit as PRMan sorts through it's data to populate the AOV image.<br><br>
##How to use custom AOV's<br>
At the bottom of the layers tab is a section called Renderman AOV's In this section create a new AOV with the '+' symbol and name it whatever you want (tip: spaces must be represented by an underscore.  Otherwise they will break).  From the dropdown select "Custom".  Below the dropdown you'll see a text box where you can enter the name of the AOV pass.  A list of these passes can be found [here](https://renderman.pixar.com/resources/current/RenderMan/risAOVs.html).  Please note that currently only color passes are supported: __Pworld, __Nworld, __depth, __st, __Pref, __Nref, __WPref, and __WNref.  Full support for all AOV types (color, vector, normal and float) will be in a future release.
##How to use custom LPE's<br>
