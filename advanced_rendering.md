#Introduction#
<b><i>Why advanced settings?</i></b><br><br>

There are render settings that do not belong to any other category or section. They provide access to general optimization as well as changing the overall behavior of the rendering process. <br>

<br>

####Wordlist####
<i>Cache</i> is a component that stores data so future requests for that data can be served faster; the data stored in a cache might be the result of an earlier computation, or the duplicate of data stored elsewhere.<br>
<i>Core</i> is the main processing machine inside a computer's central processing unit (CPU).  Most modern CPU's have multiple cores.<br>
<i>Recompile</i> is when Blender for PRMan rewrites its output RIB files due to some change in the scene.<br>
<i>RIBs</i> are a type of file that PRMan uses to store information about the scene it is rendering.  RIB files can contain geometry information, lights, materials, camera information, animation data, and even references to other RIBs.<br>
<i>Threads</i> are individual tasks that a program executes.  With modern CPUs, multiple threads can be run in parallel.<br>

<br><br><br><br>



#Advanced#
<b><i>Properties > Render > Advanced</i></b><br>
<br><br>

<b>Shading Rate</b> <i>(decimal number)</i>, a value of one will provide near pixel level details as seen from the render camera. Lower values provide additionally finer details and values above one can be useful for faster preview calculations. May be overridden by attributes found in <i>Properties > Object > Shading and Visibility > Override Default Shading Rate</i>.<br><br>

####Pixel Filter####
<b>Gaussian</b>  This filter changes each pixels color by averaging it with the surrounding pixels.  This is a good all around filter to use although it sometimes blurs out fine detail.</i><br>
<b>Sinc</b>  This filter works to remove high frequency noise while leaving details intact.  Can cause ringing artifacts around high contrast areas though.</i><br>
<b>Box</b>  This filter also changes a pixels color by averaging it with the surrounding pixels, but in a different way than Gaussian filtering.<br>
<b>Size X</b>  The size of the horizontal region the filter will sample from.<br>
<b>Size Y</b>  The size of the vertical region the filter will sample from.<br>
<br>

<b>Light Localized Sampling</b>, <i>(enable/disable)</i> This feature is designed to reduce noise in scenes with multiple light sources.<br>
<br>

####Bucket Order####
<b>Random</b>  Render boxes will appear across the image in a random order.<br>
<b>Spiral Rendering</b>  Render boxes will appear in the center of the image and expand in a clockwise spiral.<br>
<b>Hilber Spacefilling Curve</b>  Render boxes will appear in 'groups' across the image.<br>
<b>Reverse Vertical</b>  Opposite of <i>vertical</i>, lines move from bottom to top.<br>
<b>Reverse Horizontal</b>  Opposite of <i>Horizontal</i>, lines move from right to left.<br>
<b>Vertical</b>  Render boxes will move down the image one row at a time top to bottom.<br>
<b>Horizontal</b>  Render boxes will move across the image one column at a time left to right.<br>
<br>

####Action####
<b>Export RIB Only</b>, exports <i>.rib</i> files for the scene but does not render them.  This allows a user to render the file at a later point using the <i>PRMan command line utility</i>.<br>
<b>Export RIB and Render</b>, exports <i>.rib</i> files for the scene and then runs <i>PRMan</i> to render them.  Depending on the display driver selection, the rendered result will appear in either Blender's image editor or the 'it' viewer.<br>
<b>RIB Output Path</b> <i>(text, example) </i> //../rib/{blend}_####.rib, where "//" is the path of current blender file. *".."* means go up one folder. *"/rib/"* is a useful subfolder for scene description files. The identifier *{blend}* is conveniently labeled with the matching scene name. The number signs "####" will be replaced by the current animation frame prefixed by zeroes as needed. Alternatively the identifier *$OUT* can be used instead of *"//"*, which is set in the add-on preferences.<br>
<br>

####Misc####
<b>Output Stats</b> <i>(enable/disable)</i> used to print statistics to /tmp/stats.txt after rendering <br>
<b>Open Last Stats</b>, used to conveniently open statistics file (if it exists).<br>
<b>Always Recompile Textures</b> <i>(enable/disable)</i>.  Under normal circumstances the exporter will run the <i>txmake</i> utility only on textures that have changed since the last render.  This saves valuable time during the export process.  Enabling this checkbox forces the utility to run on each texture every time the <i>render</i> button is pressed.<br>
<b>Cache RIB Generation</b> <i>(enable/disable)</i>.  Under normal circumstances, the exporter will only generate <i>.rib</i> files for the geometry and/or materials that have been changed since the last render.  This can also save time during the export process.  Enabling this checkbox forces the exporter to generate <i>.rib</i> files for all objects and materials every time the <i>render</i> button is pressed.<br>
<b>Rendering Threads</b> <i>(whole number)</i>, used to limit the amount of processor cores available to the rendering program. A value of -1 will use all cores except one, which may allow better interactivity <i>during</i> rendering. The number 0 will use all available cores and is suggested for final renders.<br>