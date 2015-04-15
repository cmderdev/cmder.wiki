To add an entry in the Windows Explorer context menu to open Cmder
in a specific directory, paste this into a `OpenCmderHere.reg` file
and double-click to install it.

Then press they Windows + Pause keys to open the System Settings,
got to Advanced Settings and add the Environment variable
`CMDER_INSTALL_DIR` to point to the path of your 

Open at a specified directory
=======

Small tip for *Windows* guys who wants to get this kind of thing : 

![Cmder Here](http://i.imgur.com/j4hx9ml.png)

Open the registry by typing `regedit` in the Windows start menu searchbar 

Navigate to `HKEY_CLASSES_ROOT\Directory\Background\shell`, then right click on `shell` directory and create a new key that you will name `Cmder` :

![New key](http://i.imgur.com/UsiELJR.png)

This key should have a value which will be the text displayed in the context menu :

![Contextual text](http://i.imgur.com/lpdY1lE.png)

Now right click on the `Cmder` key you've just created and create a new key named `command` (mandatory) in it, then set it's value to the path of Cmder bin : 

![Path to Cmder](http://i.imgur.com/kIsb1IL.png)

Don't forget to add the `/START "%v"` option after the `.exe` so Cmder will open at the right path.

That's it. Hope that helps 