Simply put, you can set the layout of your Addon by right clicking in the client browser and manipulating positions.

The layout can be saved for the Addon.  The layout file should be saved within the Addon's folder.

In order to reference to your layout.xml file, you must include the following line:
```
AddonName.Form:LoadLayout("my_addon_layout.xml");
```
The line above should appear right before this chunk at the end of your init() function:
```
AddonName.Form:Show();
end
```
