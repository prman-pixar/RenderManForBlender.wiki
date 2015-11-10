#Overview
Each light object in the scene has a <i>Light Shader</i> applied to it.  This shader is responsible for determining how the lamp functions.  A number of the basic shader functions are set based on the selections made in the lamp object data tab, however, there are a number of useful settings that are handled within the node itself.  Please note the light type is set with the lamp object data, not the Light Shader.  For instance using a <i>PxrStdAreaLight</i> with a Sky lamp will result in a sky lamp for the scene.

##Light shader types
* <i>PxrStsAreaLight</i>: This light shader is valid whenever the <i>Area</i>, <i>Spot</i>, <i>Distant</i>, or <i>Point</i> lamp is selected.
* <i>PxrStdEnvDayLight</i>: This light shader is valid whenever the <i>Sky</i> lamp is selected.
* <i>PxrStdEnvMapLight</i>: This light shader is valid whenever the <i>Environment Light</i> lamp is selected.

##Shader options
<i>PxrStdAreaLight</i>
* <i>Color</i>: Sets the RGB color of the light.
* <i>Light Primary Visibility</i>: Selecting this option makes the light visible to the camera.
* <i>Exposure</i>: This sets the power of the light.  Each whole number effectively doubles the illumination of the one before it.
* <i>Color Temperature</i>: If selected this option overrides the main color swatch and substitutes a blackbody color that is set with the temperature option.
* <i>Emission Texture</i>: Colors the light's emission with a texture map.  The resolution sliders should be set to the resolution of the image used.  The scale and offset sliders have the same function as they do in the PxrTexture node.
* <i>Component Weights</i>: These two sliders scale the lights <i>diffuse</i> and <i>specular</i> influence.