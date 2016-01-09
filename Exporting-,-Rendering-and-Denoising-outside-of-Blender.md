#Introduction#
In some cases, a user may want to perform the actual rendering, texture compression and/or denoising process outside of the Blender application.  The Renderman installation includes multiple command line executable programs, including the standalone <i>PRMan</i> renderer, the <i>denoise</i> denoiser, and the <i>txmake</i> texture creator.<br><br>
Why would you want to render this way?<br>
* Scene uses too much RAM for both Blender and PRMan to run at the same time.  Keep in mind that for PRMan to render from within Blender, it has to keep it's own copy of the scene in RAM in addition to Blender's.  In some cases this can max out the available RAM on a users computer.  Rendering through the PRMan executable allows you to shut down Blender and gain valuable RAM back.
* It's faster.  Rendering an .rib from the PRMan executable without Blender running is the fastest way to render a scene due to PRMan not having to communicate with Blender or the 'IT' image viewer while rendering.  While the time saving may not be that significant for a frame or two, over the course of a hundred frame animation it adds up.
* The denoise executable has options that are not accessible from within Blender.  The denoiser has the ability to do cross frame processing, where it looks at the noise of the frames on both sides of the one it's currently working on.  This allows it to tailor the noise reduction so that it blends better with those frames.  As of now there is no way to select this option from within Blender.<br><br>

<i>Note</i>: While the <i>txmake</i> executable was mentioned above, thanks to recent additions to the exporter virtually all of it's options can be accessed from within Blender.<br><br>

#External Rendering Workflow#
* Set Blender to only export the .rib files.  This option is found in the 'advanced' dropdown of the Rendering options tab.  Remember if you're rendering an animation you should put '####' in the output file name to allow for frame numbers to be added.<br>
* Render the .rib file(s)<br>
** For Windows: Locate the PRMan executable.  If you performed a default installation it will be located at C:\Program Files\Pixar\RenderManProServer-20.x\bin.  Once you have located the .exe you can select all the .rib files and drag them onto the PRMan icon.  It will then batch render the files one at a time.<br>
** For Linux: Navigate to the PRMan executable.  If you performed a default installation it will be located at \opt\pixar\RenderManProServer-20.x\bin.  Linux does not have drag and drop capability so you will have to enter each filename individually or use some kind of script generator to do batch rendering.<br>
Commands to use to start rendering: ./prman -cwd <i>(path to .rib file)</i> <i>(path to next .rib file)</i> <i>etc....</i>