#Overview
Each light object in the scene has a <i>Light Shader</i> applied to it.  This shader is responsible for determining how the lamp functions.  A number of the shader functions are set by the selections made in the lamp object data tab (such as the lamp type, size and cone angles), however, there are a number of useful settings that are handled within the node itself.  
<i>Please note the settings in the light object data will override the settings in the light shader node if they do not match up.</i>  For instance using a <i>PxrStdAreaLight</i> node with a light that is set to <i>Sky</i> in the object data will result in a sky lamp for the scene, not an area light.

##Light shader types
* <i>PxrStsAreaLight</i>: This light shader is valid whenever the <i>Area</i>, <i>Spot</i>, <i>Distant</i>, or <i>Point</i> lamp is selected.
* <i>PxrStdEnvDayLight</i>: This light shader is valid whenever the <i>Sky</i> lamp is selected.
* <i>PxrStdEnvMapLight</i>: This light shader is valid whenever the <i>Environment Light</i> lamp is selected.

##Shader options
Please refer to the [Renderman documentation](https://renderman.pixar.com/resources/current/RenderMan/risLights.html) for more information on the shader settings and what they do.