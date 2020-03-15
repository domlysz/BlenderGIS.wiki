This tool import common image format associated with a [worldfile](https://github.com/domlysz/BlenderGIS/wiki/worldfile) that georeference it or **geotiff** file that embed georeferencing informations directly in tiff tags.

**Usage :** start the operator, select a file and set import options

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/bgis_menu_georaster.jpg)
![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/georaster_import_dialog.jpg)


The addon offers differents ways to import a raster image map

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/georaster_import_modes.jpg)

  - **Basemap on new plane** mode creates a new plane mesh that match the geographic position of the raster. This mesh is then textured by UV mapping with the raster image.

  ![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/georaster_on_plane.jpg)

  - **Basemap as background image** adds the raster to the 3D view as empty image. It doesn't create any mesh. Nota : with this mode rotation parameter cannot be taken into account.

  - **Basemap on mesh** can be used to automatically UV map the raster on an existing mesh.

  ![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/georaster_on_Mesh.jpg)

  - **DEM as displacement texture** can be used to warp a mesh with the displace modifier. See the [dedicated wiki page](https://github.com/domlysz/BlenderGIS/wiki/Import-DEM-grid) for .


**Material node setup**

The raster is applied on mesh as a material texture. This material is setting via shader nodes for both Blender Internal and Cycles engine.

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/georaster_material_node_setup.jpg)

**Troubles**

* If you don't see any texture on the mesh, try to config 3d view display and shading properties:
    * Switch to texture mode
    * Tick *Textured solid* in shading properties panel

* If the imported image appeared fully black, try to config. the light according to the scene (for example try the sun light type)

* Because the scene can be very large, don’t forget to configure camera clipping distance according to the scene. If you still see black faces error on render image after setting clip end distance try to set the clip start distance closer to the scene, it will help Blender to improve vertex position according to the Z depth of the camera.
