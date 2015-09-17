#Introduction#
<b><i>What is sampling?</i></b><br><br>

<i>In computer graphics images are precisely painted by a computer program based on numbers. To know what color to draw for each pixel the program needs to perform many calculations and then estimate the final color for that single pixel. The precision in the result is determined by the amount of meaningful computations performed which is also called taking samples.</i>

<br><br>


#Sampling Settings#
<b><i>Properties > Render > Sampling</i></b><br>
<br>
<b>Pixel Variance</b>, a tolerance value used to determine when to automatically calculate additional samples. A lower value can reduce noise at the cost of more samples and rendering time.<br>
<b>Min Samples</b>, used to set a required minimal level of samples for each pixel.  After this limit is reached, adaptive sampling is enabled and the pixel will stop rendering when either the pixel variance value is reached or the max sample count is hit.<br>
<b>Max Samples</b>, used to limit the maximum amount of samples any pixel may receive.  Rendering will stop at this point even if the pixel variance value is not reached.  if the pixel variance is set to 0 then every pixel will render for this many samples.<br>
<b>Specular Depth</b>, used to limit the maximum amount of bounces for reflections and refractions.<br> 
<b>Diffuse Depth</b>, used to limit the maximum allowed bounces for diffuse (dull) light-rays.<br>
<b>Integrator</b>, used to select the rendering algorithm used to sample the 3D scene and produce an image.  For more details on each option, refer to the [integrator](https://github.com/bsavery/PRMan-for-Blender/wiki/integrator) page.  For most users, <i>PathTracer</i> and <i>VCM</i> are the two that will be used most often.

For *PathTracer* and *VCM* integrators *clampDepth* and other optimizing attributes in the advanced settings may limit the *Depth* influence of bounced light. See [*Integrator*](https://github.com/bsavery/PRMan-for-Blender/wiki/integrator) for such attributes. 

The sampling <i>Depth</i> budgets may also be <i>overridden</i> with <i>Trace sets</i> or per object in <i>Properties > Object > Ray Tracing > Override Default Ray Tracing</i>. 