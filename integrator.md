#Introduction#
<b><i>What is an integrator?</i></b><br>
...
<br><br>

####Available Integrators####
* Visualizer
* VCM
* ValidateBxdf
* PathTracer
* DirectLighting
* Default
* DebugShadingContext

<br><br>

# Quick Overview #

<b><i>Properties > Render > Sampling > Integrator</i></b><br><br>

####Visualizer####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br>

####VCM####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br>

####ValidateBxdf####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br>

####PathTracer####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br> 
<br>

####DirectLighting####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br>

####Default####
See ...<br>
<br>

####DebugShadingContext####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br><br><br><br>

# Integrators in Depth #

<b><i>Properties > Render > Sampling > Integrator</i></b><br><br>

<br><br>

##Visualizer##

####Style####
<b>st</b>, normalized st-coordinates (?).<br>
<b>normals</b><br> 
<b>flat</b>, a random flat color is used for each <i>Trace set</i> or object pass <i>id</i>. (?)<br>
<b>shaded</b>, simple N dot V shading providing camera <i>facing ratio</i>. Inverted normals are flipped.(?)<br>
<b>bxdf</b>, as if the scene was lit by a single light attached very close to the camera.(?)<br><br>

<b>Wireframe</b>, <i>(enable/disable)</i> used to overlay image with wireframe.<br>
<b>normalCheck</b>, <i>(enable/disable)</i> used to reveal inverted normals as bright orange.<br>
<br><br>

##VCM##
<br><br>

##ValidateBxdf##
<br><br>

##PathTracer##
<br><br>

##DirectLighting##
<br><br>

##Default##
See ...
<br><br>

##DebugShadingContext##
<br><br>