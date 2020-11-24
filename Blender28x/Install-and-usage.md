**Install**

This addon require at least Blender v2.80 to work correctly (old code for Blender 2.79 is still available in the dedicated branch). It also optionally rely on [GDAL](https://github.com/domlysz/BlenderGIS/wiki/How-to-install-GDAL) for advanced features.

Download source archive from latest release.

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/install_git_download.jpg)

Then open Blender User Preferences (under edit menu) and use the **Install...** button to install the addon from the downloaded zip. Don’t forget to enable the addon and save preferences settings.

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/install_from_file.jpg)

**Linux users warning** : for Linux users who choose to install Blender through [`ppa:thomas-schiex/blender`](https://launchpad.net/~thomas-schiex/+archive/ubuntu/blender), you may need to update Numpy to match the Python version of Blender. To do that, reinstall Numpy with pip : `sudo apt-get install python-pip python3-pip` and then `sudo pip3 install -U numpy`

**Usage**

All tools are available in a new dedicated *GIS* menu.

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/bgis_menu_location.jpg)

The geoscene manager panel is available from the 3d view properties panel.

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/geoscene_panel.jpg)
