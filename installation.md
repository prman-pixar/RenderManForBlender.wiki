The PRMan for Blender add-on works as a bridge between *Pixar's RenderMan* and the *Blender animation software*. RenderMan is free for non-commercial uses. If you want to use it commercially or need more than one license, please contact rendermansales@pixar.com.

<br>
[Installing and starting RenderMan for Blender Video]()

[Video](https://www.youtube.com/watch?v=-8m6udHf24Y)

#Simple Installation#
***For most users***

<br>

###Blender###
<b>[Install Blender](http://www.blender.org/manual/getting_started/installing_blender/index.html)</b>, if you haven't already. The add-on require at least Blender version 2.75a.<br>

<br>

###RenderMan###
<b>[Download and Install RenderMan](http://rendermansite.pixar.com/view/get-renderman)</b>. At a minimum you need to install RenderMan Pro Server.  For the full experience and to use the Interactive Renderer, select "Show all packages" when installing and install any version of RenderMan Studio (even if you don't have Autodesk's Maya). If you choose to *not* install RenderMan to the default location you will have to additionally follow an advanced step below, thus, it is *recommended* to install to the default path.<br>

<br>

###PRMan-for-Blender Add-on###
<b>[Download this add-on](https://github.com/bsavery/PRMan-for-Blender/archive/master.zip)</b>. Only download the addon from this location.<br>

<b>Unzip and install the addon folder</b><br>

<i>Option A:</i> If the file is still zipped, unzip the PRMan-for-Blender-master.zip file. 
Take the PRMan-for-Blender-master folder and move it to the Addons folder for Blender.  To find this folder go to your Blender installation and navigate to the following area: Blender/2.75/scripts/addons
For more options of places to install the addon follow [these instructions](http://www.blender.org/manual/getting_started/installing_blender/directorylayout.html).

<i>Option B:</i> In Blender open the *User Preferences* window. Under the *'Add-ons'* tab select *'Install from File'* and locate the zipped "PRMan-for-Blender-master" folder.  Double-click on the zipped folder and the add-on will install. 

<i>Option C:</i> For Mac OSX only. Right click on the Blender app and choose 'Show Package Contents'. Navigate to: Contents -> Resources -> 2.75 -> scripts -> addons and paste the unzipped folder here.

<b>Enable the addon</b>. Activate the plugin with the checkbox under Add-ons. It is found at *"Blender > Info Editor > File > User Preferences > Add-ons > (Categories) Render > Render: PRMan Render Engine"*. 
Optionally click on (User Preferences) *Save User Settings*. This will activate the addon next time you start Blender as well.

<b>Switch Render Engine in Blender</b> to *PRMan Render* using the *Info Editor* bar. Optionally click on *Info Editor > File > Save Startup File*. This will save PRMan as the default renderer when starting Blender.

<br><br><br>

#Advanced Installation#
***Only use if Pixar's RenderMan Pro Server was installed to a non default location***

<br>

The PRMan for Blender addon automatically finds the latest version of RenderMan Pro Server and sets itself up to use that. However, if you installed RenderMan Pro Server to a non-default directory or want to use a specific version (not just the latest installed) you need an additional step. Simply set the RMANTREE environment variable to point at the directory where RenderMan Pro Server is installed. Instructions for setting environment variables for RenderMan are [here](https://renderman.pixar.com/resources/current/RenderMan/install.html). 