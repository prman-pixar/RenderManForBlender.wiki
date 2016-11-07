#Introduction#
When a render is started, Renderman will produce an output buffer with the resulting image.  This buffer then needs to be written to an output file.  Renderman has several different formats and options for render outputs, and which one is chosen largely depends on what the user plans to use the output for.<br><br>
#Internal Rendering Output#
The output format for any images rendered internally to Blender depends on the settings in the *output* panel of the render tab.  This panel will be familiar to any existing users of Blender and contains the same options that are used when rendering with Cycles or the BI engine.
#External Rendering Output#
The format for any external rendering is set in the *External Render* panel in the render tab.<br><br>
*Output Format*:
* **EXR**.  This is a high dynamic range EXR image.  This is the highest quality output from Renderman, and should be used when further image processing (such as compositing) is needed.
* **TIFF**.  This is a compressed range legacy image format.  Unless there is a compelling reason to use this, you’re better off using the EXR output.
* **IT**.  This is not an image output, per se.  Rather it states that the rendering buffer will be sent to the IT viewing program, which is included with the Renderman download.  Once the image has finished rendering, a number of additional processes can be done in IT before exporting the buffer to a standard image format (such as PNG or TIFF).<br><br><br>

#Notes#
Please note that there are no options for setting EXR format or compression here.  The output format setting only applies to the single layer ‘beauty pass’ that is exported with every render.  Multilayer files, however, do have EXR options in the layer tab.  This gives you increased flexibility when creating multiple output files.
