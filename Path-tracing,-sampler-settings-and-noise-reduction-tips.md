#Introduction#
PRMan's RIS mode uses a sophisticated brute force path tracer to render a 2D image from a 3D scene.  While it is much easier to produce high quality images compared to PRMan's historic REYES mode, RIS is often significantly slower to render due to the high computational requirements for path tracing.  However, there are a number of settings that can be tweaked to optimize the rendering process, so it helps to understand what those settings do and how they affect the results.<br><br>

WARNING: Dry and boring technical discussion below......<br><br>

#Ray Types#
There are several different types of rays used in PRMan depending on what part of the tracing process is being acted on.
* <i>Camera rays</i>: These are the initial rays sent out from the camera plane into the 3D space.  When you set the min/max number of samples you are controlling how many of these rays will be fired, per pixel, in order to generate the image.  They are one of the most important ray types as they determine how well detail is resolved in the final image, especially when motion blur or defocus effects are used.  They are also the most computationally expensive ray type.
* <i>Indirect rays</i>: These are the rays that are generated once a camera ray hits an object.  They are then responsible for tracing the light path through the remainder of it's bounces.
* <i>Light/BXDF rays</i>: When a camera or indirect ray hits a surface, another indirect ray is fired off based on the surface characteristics.  In addition, a second ray will be sent out directly towards a known light source (such as an area lamp).  This ray determines if (and how) that light source directly affects the surface.
* <i>Diffuse, Specular, Subsurface, Refractive rays</i>: These are specific indirect rays that can be fired from a surface.  Exactly which ray is used depends on material settings as well as sampling options.<br><br>

#Noise#
Image noise is an unfortunate side effect of the path tracing process.  It occurs when pixels aren't sampled enough times to account for every possible light path in a scene.  Doing so is pretty much impossible, so the goal is to reduce the noise to a level where it isn't perceptible.  There are several different sources of noise, and each one can be reduced using certain parameters in the sampler settings.  The following parameter examples use the PxrPathTracer integrator.
* <i>Aliasing noise, DoF noise and motion blur noise</i>: This noise is caused by an insufficient number of camera rays being traced.  Increasing the max samples parameter causes more camera rays to be fired.
* <i>Diffuse/Specular/Refraction/Subsurface noise</i>: This noise is caused by insufficient indirect rays being fired for a particular surface type.  Increasing the 'numIndirectSamples' parameter can fix this noise.
* <i>Specular/Shadow noise</i>: This noise is caused by insufficient light/BXDF samples.  Both parameters should be increased in equal amounts to solve this noise.