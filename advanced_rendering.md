#Introduction#
<b><i>Why advanced settings?</i></b><br><br>

There are render settings that do not belong to any other category or section. They provide access to general optimization as well as changing the overall behavior of the rendering process. <br>

<br>

####Wordlist####
<i>Cache</i> is a component that stores data so future requests for that data can be served faster; the data stored in a cache might be the result of an earlier computation, or the duplicate of data stored elsewhere.<br>
<i>Core</i> is the main processing machine inside a computer's central processing unit (CPU).  Most modern CPU's have multiple cores.<br>
<i>Recompile</i> is when PRMan for Blender rewrites its output RIB files due to some change in the scene.<br>
<i>RIBs</i> are a type of file that PRMan uses to store information about the scene it is rendering.  RIB files can contain geometry information, lights, materials, camera information, animation data, and even references to other RIBs.<br>
<i>Threads</i> are individual tasks that a program executes.  With modern CPUs, multiple threads can be run in parallel.<br>

<br><br><br><br>



#Advanced#
<b><i>Properties > Render > Advanced</i></b><br>
<br><br>
<b>Display Update Interval</b>, this determines how often the image is updated when rendering directly to Blender.  Setting this too low may result in slow rendering due to constant disc write activity.  Tip: If using the denoise feature while rendering internally, setting this to a high number will help counteract the slowdowns that come from writing the large EXR files that this mode requires.<br>
<b>Import AOV's</b>, when rendering into Blender, activating this will attempt to load any extra AOV outputs into the image editor.  This makes them available to the compositor through the image read node.<br>
<b>Shading Rate</b> <i>(float number)</i>, a value of one will provide near pixel level details as seen from the render camera. Lower values provide additionally finer details and values above one can be useful for faster preview calculations. May be overridden by attributes found in <i>Properties > Object > Shading and Visibility > Override Default Shading Rate</i>.  Please note that in RIS mode, the shading rate mainly affects how an object is tesellated by the renderer, and this typically only comes into play when displacement is used.<br><br>
<b>Cache Sizes</b> <i>(integer)</i>.  these settings control the sizes of several caches Renderman uses while rendering.  Under most situations these do not need to be altered unless errors are being generated.<br><br>
<b>Dark Falloff</b> <i>(float number)</i>, this feature can potentially speed up rendering by making the integrator spend less time working on darker areas of the image.<br><br>
<b>Separate Diffuse/Specular Depths</b>, this option only applies to the default Path Tracing integrator.  It causes the renderer to track the number of diffuse or specular ray bounces independently of each other.  This makes the resulting image more realistic, but can also increase render times.<br><br>
<b>Sample Motion Blur</b>, if this is enabled, Renderman will blur the areas of the image that are moving from frame to frame.  If it is disabled the output image will not be blurred, but the motion will still be calculated and can be output using the dPdtime AOV.  This allows for an image to be blurred in post production.<br><br>
####Pixel Filter####
<b>Gaussian</b>  This filter changes each pixels color by averaging it with the surrounding pixels.  This is a good all around filter to use although it sometimes blurs out fine detail.</i><br>
<b>Sinc</b>  This filter works to remove high frequency noise while leaving details intact.  Can cause ringing artifacts around high contrast areas though.</i><br>
<b>Box</b>  This filter also changes a pixels color by averaging it with the surrounding pixels, but in a different way than Gaussian filtering.<br>
<b>Size X</b>  The size of the horizontal region the filter will sample from.<br>
<b>Size Y</b>  The size of the vertical region the filter will sample from.<br>
<br>

<b>Light Localized Sampling</b>, <i>(enable/disable)</i> This feature is designed to reduce noise in scenes with multiple light sources by enabling a more sophisticated algorithm for choosing which light source is directly sampled at every bounce point.<br>
<br>

####Bucket Order####
<b>Random</b>  Render boxes will appear across the image in a random order.<br>
<b>Spiral Rendering</b>  Render boxes will appear in the center of the image and expand in a clockwise spiral.<br>
<b>Hilber Spacefilling Curve</b>  Render boxes will appear in 'groups' across the image.<br>
<b>Reverse Vertical</b>  Opposite of <i>vertical</i>, lines move from bottom to top.<br>
<b>Reverse Horizontal</b>  Opposite of <i>Horizontal</i>, lines move from right to left.<br>
<b>Vertical</b>  Render boxes will move down the image one row at a time top to bottom.<br>
<b>Horizontal</b>  Render boxes will move across the image one column at a time left to right.<br>
<i>NOTE:</i>Some render features require specific bucket orders to work correctly.  For instance, recovery will not work with Spiral, Hilbert or Random modes.  A good rule of thumb is to only use Hilbert, Spiral or Random mode if you are rendering to the 'it' viewer. 
<br>
<br>



####Misc####
<b>Output Stats</b> <i>(enable/disable)</i>, used to print detailed rendering statistics to /<i>(Output Directory)</i>/stats.xml after rendering.  This XML file can be opened with a web browser such as Google Chrome<br>
<b>Open Last Stats</b>, used to conveniently open statistics file (if it exists).<br>
<b>Open last RIB Scene File</b>, opens the last .rib file generated by the exporter.<br>
<b>Always Recompile Textures</b> <i>(enable/disable)</i>.  Under normal circumstances the exporter will run the <i>txmake</i> utility only on textures that have changed since the last render.  This saves valuable time during the export process.  Enabling this checkbox forces the utility to run on each texture every time the <i>render</i> button is pressed.<br>
<b>Cache RIB Generation</b> <i>(enable/disable)</i>.  Under normal circumstances, the exporter will only generate <i>.rib</i> files for the geometry and/or materials that have been changed since the last render.  This can also save time during the export process.  Enabling this checkbox forces the exporter to generate <i>.rib</i> files for all objects and materials every time the <i>render</i> button is pressed.<br>
<b>Rendering Threads</b> <i>(whole number)</i>, used to limit the amount of processor cores available to the rendering program. A value of -1 will use all cores except one, which may allow better interactivity <i>during</i> rendering. The number 0 will use all available cores and is suggested for final renders.<br>