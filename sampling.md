#Introduction#
<b><i>What is sampling?</i></b><br><br>

<i>In computer graphics images are precisely painted by a computer program based on numbers. To know what color to draw for each pixel the program needs to perform many calculations and then estimate the final color for that single pixel. The precision in the result is determined by the amount of samples taken.</i>

<br><br>


#Sampling Settings#
<b><i>Properties > Render > Sampling</i></b><br>
<br>
<b>Pixel Variance</b>, a tolerance value used to determine when to automatically calculate additional samples. A lower value can reduce noise at the cost of more samples and rendering time.<br>
_Note_ Pixel Variance only applies to adaptive sampling, When pixelvariance is greater than zero, adaptive sampling is enabled.<b>  However, if you set minsamples equal to maxsamples, the sampling is fixed and is no longer adaptive.

<b>Min Samples</b>, used to set a required minimal level of samples for each pixel.  After this limit is reached, adaptive sampling is enabled and the pixel will stop rendering when either the pixel variance value is reached or the max sample count is hit.  Entering '0' will automatically set the min samples to the square root of the max sample parameter.<br>
<b>Max Samples</b>, used to limit the maximum amount of samples any pixel may receive.  Rendering will stop at this point even if the pixel variance value is not reached.  if the pixel variance is set to 0 then every pixel will render for this many samples.<br>
<b>Specular Depth</b>, used to limit the maximum amount of bounces for reflections and refractions.<br> 
<b>Diffuse Depth</b>, used to limit the maximum allowed bounces for diffuse (dull) light-rays.<br>
<b>Incremental</b>, determines how the image is rendered.  When enabled the renderer will calculate one sample per pixel across the entire image and continue this round robin sampling until reaching the sample limits.  When disabled the renderer will calculate all samples per pixel before moving on.  While non-incremental rendering is usually faster, incremental allows you to see a low quality preview of the image much sooner.  In addition, some features (such as checkpointing) and render integrators (such as PxrVCM) require incremental rendering.  In these cases incremental rendering is automatically enabled.<br>
<b>Integrator</b>, used to select the rendering algorithm for sampling the 3D scene and produce an image.  For more details refer to the [*Integrator*](https://github.com/bsavery/PRMan-for-Blender/wiki/integrator) page. In general, <i>PathTracer</i> and <i>VCM</i> are most useful.<br><br>
<i>Helpful Tip</i>: The max depths don't need to be set very high in order to capture most lighting interactions.  Unless you have transparent/refractive objects (like glass) both diffuse and specular depth limits can be set as low as 2 or 3.<br><br>

The sampling <i>Depth</i> budgets may be <i>overridden</i> with <i>Trace sets</i> or per object in <i>Properties > Object > Ray Tracing > Override Default Ray Tracing</i>. Integrator specific attributes may also limit their effect.