#Introduction#
<b><i>What is an integrator?</i></b><br><br>

In simple terms, the integrator is responsible for tracing the way light travels through the scene, which is the first stage in turning a virtual 3D scene into a 2D image. Because light is capable of many complex effects, most rendering integrators only look for a subset of these effects in order to keep rendering times reasonable. RenderMan RIS has several available raytracing integrators, and each one is tuned for different uses and lighting situations.<br>
A brief summary of each integrator is listed below.  If you are looking for detailed information on the settings for each integrator, links into the main Renderman documentation are also provided.  
<br><br>
<i>Helpful Tip</i>: PxrPathTracer, PxrVCM and PxrUPBP are the only three options designed to create realistic images.  All of the other integrators are designed for troubleshooting or debugging.<br><br>
<i>Helpful Tip 2</i>: While this is not a hard and fast rule, in many cases the Path Tracer excels at outdoor scenes or scenes lit with Image Based Lighting (IBL).  The VCM and UPBP integrators are more useful for interior scenes or other situations with complex indirect lighting, including caustics and volumetric caustics.<br><br>

#Path Tracing Methods#
<i>Path Tracing:</i> Path Tracing is the main method PRMan's RIS mode uses to render a scene.  A virtual light ray is sent into the scene from the camera.  That light ray then strikes an object in the scene.  Depending on the BXDF assigned to the object, the light ray will either be reflected, absorbed, or transmitted.  The ray will continue to bounce around until it either runs out of energy or reaches a 'bounce' limit set by the user.  To aid in rendering the direct illumination, at each bounce point the renderer will also attempt to fire a ray from that point directly to one of the light sources in the scene.  This source is picked through a sophisticated procedure that looks at a lights intensity, its distance to the object, and its distance to the camera.<br><br>
<i>Bi-Directional Path Tracing:</i> BDPT is a more complex version of <i>Path Tracing</i>.  In addition to the light rays traced from the camera, rays are also sent into the scene from the light sources.  Once both of these rays have reached their maximum bounces, the renderer then attempts to connect the bounce points of each path together.  Renderman’s implementation of Bi-Directional tracing also includes *Vertex Merging*, a type of photon tracing.  This improves the convergence of caustic light effects.<br><br>
<i>Unified Point, Beam and Path Tracing:</i> UPBP is an advanced variation on Bi-Directional tracing that includes *Beam Tracing* in addition to Vertex Merging.  This improves the convergence of light caustics in a volume (such as fog).  However, this is by far the slowest integrator currently used in Renderman.  It is also experimental in Renderman 21, so expect potential glitches and odd behavior in some instances.


##Available Integrators##
* [PxrPathTracer](https://rmanwiki.pixar.com/display/REN/PxrPathTracer)
* [PxrVCM](https://rmanwiki.pixar.com/display/REN/PxrVCM)
* [PxrUPBP](https://rmanwiki.pixar.com/display/REN/PxrUPBP)
* [PxrVisualizer](https://rmanwiki.pixar.com/display/REN/PxrVisualizer)
* [PxrOcclusion](https://rmanwiki.pixar.com/display/REN/PxrOcclusion)
* [PxrValidateBxdf](https://rmanwiki.pixar.com/display/REN/PxrValidateBxdf)
* [PxrDirectLighting](https://rmanwiki.pixar.com/display/REN/PxrDirectLighting)
* [PxrDefault](https://rmanwiki.pixar.com/display/REN/PxrDefault)
* [PxrDebugShadingContext](https://rmanwiki.pixar.com/display/REN/PxrDebugShadingContext)
