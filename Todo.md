## Implemented features
* PRMan RIS rendering and most geometry export
* Python based rib generation
* Display via 'it' (framebuffer) or file
* RIS Integrator Settings loading from Args files
* Denoise 
* Render Layers
* Physical Camera settings (vignetting, chromatic aberration, etc)
* Geo Area lights for lamp attachment or surface emission
* RIS Bxdf's and pattern nodes 
* Dupli objects
* Smoke export
* Motion Blur (deformation motion blur currently seems to need an armature on the object, though it can be empty. If existing other deformations will affect it as well), Depth of Field, etc
* Displacement
* Interactive Rendering (currently requires IT [image tool], which you get from installing the maya tools [version 2016 confirmed works, don't know about others, you don't need to install maya - run the Renderman-NC installer again, when it says there is no new version select 'show all' and install the maya tools)
* OSL support
* Test all Geometry type

## Todo
* More pattern nodes - 21
* Workflow organization
* Settings cleanup
* Documentation - Anyone who wants to help.
* Tutorials - Anyone who wants to help.
* Scene setting presets

## InProgress
* RIB archive generation - Ryan 21
* Custom display driver for blender (needed for interactive rendering directly in blender) - Brian 21
* Macro System - for custom workflow operators. - Ryan 21
* Renderman Shelf UI - Wazou 21