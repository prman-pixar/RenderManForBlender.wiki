#Overview<br>
PRMan has several different lamp types, each one geared towards a specific use.<br><br>
##Lamp Type<br>
<i>Area Lamp</i>: This lamp is one of the main workhorses of PRMan.  It adds in a lamp that emits light over a surface that is defined by the 'shape' selection boxes in the Blender light object tab.  Please note that currently the 3D view representation of this lamp will always be a square, regardless of the shape chosen.<br>
* <i>Rectangular</i>: The light is a 2D rectangular shape with dimensions set by the <i>sizeX</i> and <i>sizeY</i> parameters.<br>
* <i>Disk</i>: The light is a 2D circular disk with the radius set by the <i>radius</i> parameter.<br>
* <i>Sphere</i>:  The light is a 3D sphere with the radius set by the <i>radius</i> parameter.<br>
* <i>Cylindrical</i>:  The light is a 3D cylinder with the radius and length set by the <i>radius</i> and <i>length</i> parameters.


<i>Spot</i>: This lamp is a classic spotlight shape.  The cone angle and inner cone penumbra are set using the <i>angle</i> and <i>blend</i> settings in the blender light object tab.

<i>Distant</i>: This lamp is the equivalent of Cycles <i>sun</i> lamp.  it sends parallel light rays into a scene from an infinitely far distance away.  Useful for simulating sunlight.

<i>Point</i>: PRMan has no true point light, so this setting is mainly for maintaining compatibility with pre existing Blender projects.  It creates a very small invisible sphere light in the scene.

<i>Environment</i>: This light surrounds the scene and illuminates it from an infinitely far distance away.  It can either have a solid color or a lat-long environment map driving the illumination.  <i>See [Light Shaders](https://github.com/bsavery/PRMan-for-Blender/wiki/light_shaders) for more information</i>

<i>Sky</i>: This creates a realistic clear sky background with an integrated sun light source.  <i>See [Light Shaders](https://github.com/bsavery/PRMan-for-Blender/wiki/light_shaders) for more information</i>