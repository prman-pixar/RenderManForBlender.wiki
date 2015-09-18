#Introduction#
<b><i>What is output?</b></i><br><br>

As the computer program use numbers to paint images the resulting color for each pixel can be observed in a viewing program as well as stored in an image format. This may be the <i>combined</i> and expected result of the many various calculations. It is also possible to allow more flexible and precise control over image adjustments after initial rendering. This is done by additionally storing selected numbers from the image calculation process and using several images to dramatically or subtly adjust the resulting image. These may be standard <i>passes</i> or any <i>arbitrary output variables</i>.

Be aware that storing additional values in images may have some undesired consequences. Initially, it can more or less break the theoretically ideal WYSIWYG-workflow, the flexibility of creating art in real 3D-space, and eventually become a hinder to moving the camera or making larger changes in 3D. Additionally, this can introduce undesired workflow complexity. Furthermore, it may be adding to the initial rendering time, data storage, and network bandwidth use. In compositing a lot of *manual* setup and adjustments may be tedious and take more artist time than re-rendering from 3D. Finally, it will increase the additional calculation time in compositing. However, in certain cases and workflows it may also remove the need to re-render frames or sequences while still achieving the desired result. After setup some artists may find the fast experience of adjusting 2D-images more rewarding than doing changes in 3D. 

An <i>Interactive Rendering </i>mode is also available, and is used to allow previewing and some interactive control over the expected <i>output</i>. However, since <i>interactive</i> control require dramatic computational limitations this mode does not show the full quality of the result and is therefore not considered to be an actual <i>output</i>. There are many techniques available to speed up rendering of previews in order to gain control over the <i>output</i>. 

<br><br>

####Available Outputs####
* <i>It</i>
* <i>Automatically composited file(s)</i>
* <i>Passes</i>
* <i>AOVs</i>

<br>

####Wordlist####
<i>diffuse</i>, a dull material surface. A layer of material characteristics that does not depend on the position of the observer.<br>
<i>indirect</i>, the effect on a material based on one or more bounces of illumination.<br>
<i>specular</i>, a shiny reflective surface and/or transparent refractive material like glass or water. A layer of material properties that significantly depend on the position of the camera.<br>

<br><br><br><br>

#Output#
<b><i>Properties > Render > Output</b></i><br>
<br>
####Display Driver####
<b>It,</b> a specialized viewing software.<br>
<b>PNG</b>, an image format with web-support and high (lossless) compression.<br>
<b>TIFF</b>, a standard image data container (format).<br>
<b>OpenEXR</b>, an image format that supports High Dynamic Range values.<br>
<br>

<b>Display Image</b>, <i>example:</i> "$OUT/images/{blend}_####.{file_type}". The identifier "$OUT" is set in the Add-on Preferences at <i>Info Editor > User Preferences > Add-ons > Render: PRMan Render Engine > Preferences</i>. "/images/" will organize the images in this folder. Using {scene} as filename will name them with the current matching blender filename. The number tags "####" are filled in with different frame numbers allowing animations to be rendered. Finally, by using ".{file_type}" the correct suffix according to chosen <i>Display Driver </i> will be automatically set.<br>

<i>Recommendation for projects:</i> Projects may be organized in folders and blender files stored in a subfolder called blend. With <i>OUT (Output Root)</i> set to "//../" each project path will be automatically changed relative to the current blender file. Additionally, <i>Save Versions</i> set to 32 automatically keeps track of file iterations during production and can be very helpful when troubleshooting. It is found in <i>Info > File > User Preferences > File</i>. This safer approach to production require a project folder and a blend subfolder to avoid an inconvenient mess of files. A *"Default"* project folder with a *"blend"* subfolder is practical for simple tests. 

<b>Denoise Post-Process</b> <i>(enable/disable)</i>, a specialized post process feature used to selectively and brutally reduce certain noise in the end of a rendering process.<br>
<i>Recommendation:</i> if you are running the render from inside Blender, this feature can cause significant slowdowns unless the 'it' display driver is used.<br>
*Weaknesses:* One pixel thin bright edges may be chewed. Denoise still need a fairly high enough amount of samples to avoid artifacts. In some cases other tricks are more effective.

<br><br><br>

#Passes#
<b><i>Properties > Render Layers</b></i><br><br>

<b>Combined</b>, an automatically composited image.<br>
<b>Z</b>, depth values.<br>
<b>Normal</b>, directions of normal (as seen through camera).<br>
<b>Vector</b>, directions and speed of motion. (?)<br>
<b>UV</b>, values from UV-coordinates. (?)<br>
<b>Object Index</b>, values specified in <i>Properties > Object > Relations > Pass Index</i>. (?)<br>
<b>Diffuse Direct</b>, dull light without any bouncing.<br>
<b>Diffuse Indirect</b>, dull bounced light.<br>
<b>Diffuse Albedo</b>, underlying color of dull materials with no lighting effects applied.<br>
<b>Specular Direct</b>, reflections and refractions of light without any bouncing.<br>
<b>Specular Indirect</b>, reflections and refractions of light when bounced.<br>
<b>Subsurface</b>, effect of light scattered beneath a surface.<br>
<b>Refraction</b>, light transmitted through a surface that causes a change in index of refraction (glass).<br>
<b>Emission</b>, effect of illuminating sources prior to bounces.<br>

<br><br>

##AOVs##
<b><i>Properties > Render Layers > RenderMan AOVs</b></i><br><br>

<b>AOVs</b> (Arbitrary Output Variables) <i>Plus</i>, used to add a channel. <i>Minus</i>, used to remove selected channel.<br>
<b>Channel Name</b>, used to arbitrarily label a channel.<br>
<br>

####Channel Type####
<b>Refraction</b>, displays light transmitted through a refractive surface.<br>
<b>Subsurface</b>, displays light scattered beneath a surface.<br>
<b>Indirectspecular</b>, displays the indirect illumination from a specular object. Identical to Reflection AOV.<br>
<b>Specular</b>, displays the illumination that hits a specular object directly from a light source without bounce lighting.<br>
<b>Indirectdiffuse</b>, displays the indirect illumination from a diffuse object.<br>
<b>Diffuse</b>, displays the illumination that hits a diffuse object directly from a light source without bounce lighting.<br>
<b>Reflection</b>, displays the illumination bounced off a reflective (specular) object. It is identical to IndirectSpecular AOV.<br>
<b>Shadows</b>, displays a grayscale image of the shadows cast in the scene.<br>
<b>Caustics</b>, displays reflected and refracted light projected towards receiving (diffuse) surfaces.<br>
<b>Custom</b>, a customized AOV that can contain any combination of passes.<br>

<b>LPE String</b> <i>(string)</i>.  Box used to enter custom AOV variables and arguments (<i>for advanced users</i>).<br>
<br>

####Advanced####
<b>LPE Group</b> <i>(string)</i>.  A holdout group name can be entered here.  Only the objects in this group will appear in the AOV.<br>
<b>LPE Light Group</b> <i>(string)</i>.  A light group name can be entered here.  Only illumination from this group will appear in the AOV.<br>