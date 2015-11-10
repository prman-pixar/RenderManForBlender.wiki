#Overview<br>
The different lamps in PRMan are very similar to those used in Cycles, and are added in the same way.<br><br>
In the 3D scene window press <i>shift-A</i> and select one of the lamp types from the dropdown list.  This will add the lamp along with pre-selecting the light type in the lamps object's data tab.  In order to access the rest of the lamp's settings, click on the 'Add Renderman Node Tree' button.<br><br>
If you have the node page open you will notice that the appropriate PRMan light shader node is automatically created and linked.  If you change the light type, a shader node will be created and linked for the new light type, but the old one will remain on the page, unlinked.

##Lamp Object Data options
* <i>Shape</i>: This option selects the lamp type.  The various options are explained on the [Light Types](https://github.com/bsavery/PRMan-for-Blender/wiki/light_types) page.
* <i>Node Tree</i>: This gives the name of the node tree assigned to this lamp.
* <i>Illuminates by default</i>: This setting ties in with the [light linking](https://github.com/bsavery/PRMan-for-Blender/wiki/light_linking) function and determines how the lamp affects objects..
* <i>Shading rate</i>: This determines the quality of the light shading.  If you notice banding effects this should be lowered, however this will increase render times.