**General Setup Steps**
1 [Install Blender](http://www.blender.org/manual/getting_started/installing_blender/index.html) if you haven't already
2 [Download and Install RenderMan](http://rendermansite.pixar.com/view/get-renderman) At a minimum you need to install RenderMan Pro Server.  For the full experience and to use the Interactive Renderer, select "Show all packages" when installing and install any version of RenderMan Studio (even if you don't have Autodesk's Maya).  If you choose to *not* install RenderMan to the default location you will have to follow an additional step below, thus, it is recommended to install to the defaults.  
3 Download this addon and install following the steps below.  

**For Windows**  

Option 1:  
If the file is still zipped, unzip it using the Windows ZIP utility (right click on the file and select 'extract all...")  
Take the PRMan-for-Blender-master folder and move it to the Addons folder for Blender.  To find this folder go to your Blender installation and navigate to the following area: Blender/2.75/scripts/addons

Option 2:  
Open Blender and go to the user preferences screen.  Under the 'addons' tab select 'install from file' and locate the zipped "PRMan-for-Blender-master" folder.  Double click on the zipped folder and the addon will install.  



**For Linux** 

Option 1:  
If the file is still zipped, unzip it by right clicking on the folder and select 'Extract Here' from the options.  
Take the PRMan-for-Blender-master folder and move it to the Addons folder for Blender.  To find this folder go to your Blender installation and navigate to the following area: Blender/2.75/scripts/addons

Option 2:  
Open Blender and go to the user preferences screen.  Under the 'addons' tab select 'install from file' and locate the zipped "PRMan-for-Blender-master" folder.  Double click on the zipped folder and the addon will install.  



**For OSX**  

Unzip PRMan-for-Blender-master and copy the entire folder to match the following path:
(please adjust if you installed Blender differently) "/Applications/Blender/2.75/blender.app/Contents/Resources/2.75/scripts/addons/PRMan-for-Blender-master". To navigate beyond the Blender program right-click on "blender" program and choose show package contents.



**Additional Steps for All Systems**  

Activate the plugin with the checkbox under Add-ons. It is found at "Blender > Info Editor > File > User Preferences > Add-ons > (Categories) Render > Render: PRMan Render Engine". 

Optionally click on (User Preferences) Save User Settings. 

Switch render engine to PRMan Render using the Info Editor bar. 

Optionally click on Info Editor > File > Save Startup File.