# Introduction
This is the home of the PRMan for Blender addon.  The addon is a free way to try and learn how to use [Pixar's RenderMan](http://renderman.pixar.com/view/renderman) rendering software with the [Blender](http://www.blender.org/) animation solution.  If you're just getting started, please take a look at the links below. 
* [[Download and install the addon|installation]]
* [[Feedback and support|support]]

<br>

# Rendering
If you are used to [rendering in Blender](https://www.blender.org/manual/render/index.html) and particularly with the Cycles Renderer, then RenderMan should feel familiar.  Here are the particular features of the RenderMan render settings.
* [[Sampling|sampling]]
* [[Motion Blur|motion_blur]]
* [[Integrator settings|integrator]]
* [[Outputs (AOVs)|outputs]]
* [[Advanced Settings|advanced_rendering]]
* [[Exporting , Rendering and Denoising outside of Blender]]
* [[Path tracing, sampler settings and noise reduction tips]]<br><br><br>
* [[Tutorial: AOV's and LPE's for Dummies (and the rest of us)]]

<br>

# Materials
Supporting all the RIS [patterns](https://renderman.pixar.com/resources/current/RenderMan/risPatterns.html) and [bxdfs](https://renderman.pixar.com/resources/current/RenderMan/risShaders.html) from RenderMan, as nodes in a standard Blender node graph.
* [[Bxdfs and pattern graphs|pattern_graphs]]
* [[Textures|textures]]
* [[Displacements|displacements]]
* [[Emissive Geometry|emissive]]
* [[Volumes|volumes_shading]]

## Videos
* [Layering PBR Materials with PxrSurface video](https://www.youtube.com/watch?v=0zF3qE1FPMs)

For more information on a specific node please see the [RenderMan documentation](https://renderman.pixar.com/resources/current/RenderMan/risOverview.html) or mouse over a parameter on a node for the tooltips.

<br>

# Lamps
Standard Blender light types are supported.  Simply translated to the [RenderMan equivalent](https://renderman.pixar.com/resources/current/RenderMan/risLights.html).
* [[Adding a light|adding_lights]]
* [[Light Types|light_types]]
* [[Light Shaders|light_shaders]]

<br>

# Camera
* [[Camera types|camera_types]]
* [[Depth of Field|dof]]
* [[Physical Camera|physical_camera]]
* [[Image Plane|image_plane]]

## Videos
* [Primvars, UVSets and Filmic Tonemapper in RenderMan for Blender video](https://www.youtube.com/watch?v=Z4L8ayF674g)

<br>

# Interactive Rendering
Interactive Rendering is rendering mode that allows instant updates to a render while editing lights, materials.  It performs full lighting and shading calculations in real time to give the actual image one would see from rendering.
* [[Interactive Features|ipr_features]]
* [[Using IPR|using_ipr]]

<br>

# Other Features
* [[Rendering Particles|particles]]
* [[Rendering Hair|hair]]
* [[Rendering Smoke/Flame|smoke]]
* [[Object Settings|object_settings]]
* [[Light Linking|light_linking]]
* [[Rib Archiving|rib_archiving]]
* [[OSL|osl]]
* [[Meta Operators|metaOperators]]
