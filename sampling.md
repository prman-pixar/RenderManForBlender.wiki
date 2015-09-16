###Introduction###
<b><i>What is sampling?</i></b><br>
<i>In computer graphics images are precisely painted by a computer program based on numbers. To know what color to draw for each pixel the program needs to perform many calculations and then estimate the final color for that single pixel. The precision in the result is determined by the amount of meaningful computations performed which is also called taking samples.</i> (Lightyear)

<br><br>


###Sampling Settings###
<b><i>Properties > Render > Sampling</i></b><br>
<b>Pixel Variance</b>, a tolerance value used to determine when to automatically calculate additional samples. A lower value may reduce noise at the cost of more samples. (?)<br>
<b>Min Samples</b>, used to set a required minimal level of samples for each pixel.<br>
<b>Max Samples</b>, used to limit the maximum amount of samples any pixel may receive.<br>
<b>Specular Depth</b>, used to limit the maximum amount of bounces for reflections and refractions.<br> 
<b>Diffuse Depth</b>, used to limit the maximum allowed bounces for diffuse (dull) light-rays.<br>

The sampling <i>Depth</i> budgets may be overridden with <i>Trace sets</i> or object attributes specificly in <i>Properties > Object > Ray Tracing > Override Default Ray Tracing</i>. 