#Overview
Each light object in the scene has a <i>Light Shader</i> applied to it.  This shader is responsible for determining how the lamp functions.  A number of the basic shader functions are set based on the selections made in the lamp object data tab, however, there are a number of useful settings that are handled within the node itself.  Please note the light type is set with the lamp object data, not the Light Shader.  For instance using a <i>PxrStdAreaLight</i> with a Sky lamp will result in a sky lamp for the scene.

##Light shader types
* <i>PxrStsAreaLight</i>: This light shader is valid whenever the <i>Area</i>, <i>Spot</i>, <i>Distant</i>, or <i>Point</i> lamp is selected.
* <i>PxrStdEnvDayLight</i>: This light shader is valid whenever the <i>Sky</i> lamp is selected.
* <i>PxrStdEnvMapLight</i>: This light shader is valid whenever the <i>Environment Light</i> lamp is selected.

##Shader options
Please refer to the [Renderman documentation](https://renderman.pixar.com/resources/current/RenderMan/risLights.html) for more information on the shader settings and what they do.