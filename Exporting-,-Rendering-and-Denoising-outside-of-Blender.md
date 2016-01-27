#Introduction#
In some cases, a user may want to perform the actual rendering, texture compression and/or denoising process outside of the Blender application.  The Renderman installation includes multiple command line executable programs, including the standalone <i>PRMan</i> renderer, the <i>denoise</i> denoiser, and the <i>txmake</i> texture creator.<br><br>
Why would you want to render this way?<br>
* Scene uses too much RAM for both Blender and PRMan to run at the same time.  Keep in mind that for PRMan to render from within Blender, it has to keep it's own copy of the scene in RAM in addition to Blender's.  In some cases this can max out the available RAM on a users computer.  Rendering through the PRMan executable allows you to shut down Blender and gain valuable RAM back.
* It's faster.  Rendering an .rib from the PRMan executable without Blender running is the fastest way to render a scene due to PRMan not having to communicate with Blender or the 'IT' image viewer while rendering.  While the time saving may not be that significant for a frame or two, over the course of a hundred frame animation it adds up.
* The denoise executable has options that are not accessible from within Blender.  The denoiser has the ability to do cross frame processing, where it looks at the noise of the frames on both sides of the one it's currently working on.  This allows it to tailor the noise reduction so that it blends better with those frames.  As of now there is no way to select this option from within Blender.
* Image checkpointing is currently not available through the exporter.  Checkpointing is a neat feature where PRMan saves an output image of your scene even though it is still rendering.  This allows you to quickly evaluate how a render is progressing.  If you are doing an animation this also gives you the ability to see a rough version before the render finishes.<br><br>

<i>Note</i>: While the <i>txmake</i> executable was mentioned above, thanks to recent additions to the exporter virtually all of it's options can be accessed from within Blender.<br><br>

#External Rendering Workflow#
* Set Blender to only export the .rib files.  This option is found in the 'advanced' dropdown of the Rendering options tab.  Remember, if you're rendering an animation you should add '_####' in the output file name to allow for frame numbers to be inserted.  if you wish to use the denoiser, be sure to select the 'denoise post process' option in the output panel.  Be aware that this will not automatically run the denoiser after rendering, rather it tells PRMan to generate several AOV's in the output image that the denoiser needs to work properly.<br>
* Render the .rib file(s) by pressing the 'animation' button.<br>
** For Windows: Locate the PRMan executable.  If you performed a default installation it will be located at C:\Program Files\Pixar\RenderManProServer-20.x\bin.  Once you have located the .exe you can select all the .rib files and drag them onto the PRMan icon.  It will then batch render the files one at a time.<br>
** For Linux: Navigate to the PRMan executable through a terminal window.  If you performed a default installation it will be located at \opt\pixar\RenderManProServer-20.x\bin.  Linux does not have drag and drop capability so you will have to enter each filename individually or use some kind of script generator to do batch rendering.<br>
Commands to use to start rendering: ./prman -cwd <i>(path to the directory the .rib files are in) (path to .rib file) (path to next .rib file) etc....</i><br>
* After PRMan finishes its rendering, you will find multiple images in the output directory you specified.<br><br>

#External Denoising Workflow#
* If you selected the 'denoise post process' button on the output tab, you will find a series of large EXR files in the same directory as your output images.  These images contain a number of specialized Arbitrary Output Variables (AOV) that the denoiser needs.  In order to manually use the denoiser, first create a .txt text file that has the path name of every EXR you want to denoise.  For example, if you have 10 frames you want to denoise at C:/Program Files/Renderman you would enter the following into a blank text file:<br><br>
C:/Program Files/Renderman/frame_0001_denoise.exr<br>
C:/Program Files/Renderman/frame_0002_denoise.exr<br>
Etc......<br><br>
* Once this file is created save it to the same directory as your EXR files.
* Navigate to the location of the denoise executable.  It is in the same 'bin' folder as the PRMan executable.
* Run the denoiser in batch mode with crossframe denoising on the image sequence:<br>
"denoise --crossframe -v variance -b on C:/Program Files/Renderman/<i>(name of framelist file)</i>.txt" <i>(without quotes)</i>
* After the denoiser has run on the images, a new set of image files will be created that have '_filtered' on the end of the filename.  These are the resulting denoised images.<br><br>
<i>The steps to use the denoiser are the same for Linux, just use Linux paths in place of the Windows ones.
