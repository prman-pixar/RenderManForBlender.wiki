#Introduction#
<b><i>What is an integrator?</i></b><br><br>

In simple terms, the integrator is responsible for solving the way light travels through the scene, which is the first stage in turning a virtual 3D scene into a 2D image. Because light is capable of many complex effects, most rendering integrators only look for a subset of these effects in order to keep rendering times reasonable. RenderMan RIS has several available raytracing integrators, and each one is tuned for different uses and lighting situations.  
<br><br>

####Available Integrators####
* Visualizer
* VCM
* ValidateBxdf
* PathTracer
* DirectLighting
* Default
* DebugShadingContext

<br>

####Wordlist####
<i>Bi-Directional</i><br>
<i>BXDF</i><br>
<i>Debug</i><br>
<i>Path Trace</i><br>
<i>Vertex merging</i><br>


<br><br>

# Quick Overview #

<b><i>Properties > Render > Sampling > Integrator</i></b><br><br>

####Visualizer####
<i>Features:</i> <br>
<i>Strengths:</i> <br>
<i>Weaknesses:</i> <br>
<br>

####VCM####
<i>Features:</i> Bi-Directional path tracing with additional vertex merging.  Light paths are created from both the camera and a light source and traced independently.  Once both paths are finished a second stage attempts to connect those paths together at every bounce point.<br>
<i>Strengths:</i> Good at rendering images with caustic effects or 'difficult' lighting, for example an indoor scene with recessed light sources.<br>
<i>Weaknesses:</i> Less control over sampling. Takes longer per sample than the Path Tracer, so should not be used in scenarios where <i>PathTracer</i> excels, such as outdoor or otherwise 'easy' lighting without caustics.<br>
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