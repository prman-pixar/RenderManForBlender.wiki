#Introduction#
AOV (arbitrary output variable) and LPE (light path expression) features are some of the more powerful ones found in PRMan.<br><br>
## What is an AOV?<br>
When PRMan renders a 3D scene, it will output a 2D image with all the lights and objects present.  However, behind the scenes, PRMan is collecting all kinds of data about the scene as it renders.  Things like where objects are located, how their normals appear, what light paths are doing at each bounce and what objects are being hit by them.  AOV's allow a user to access a subset of that extra information and output it in a file.  These files can then be used in a compositing application, and might drive everything from a slight tweak to something like relighting the entire image.<br><br>
## What is an LPE?<br>
An LPE is a particular type of AOV that allows you to isolate specific light ray types and objects in your scene.  You can use this feature to, say, isolate all the specular reflection events on an sphere for later tweaking.<br><br>
## Great!  So what are the downsides?<br>
