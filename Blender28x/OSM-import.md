BlenderGIS offers the ability to import OpenStreetMap (OSM) data into Blender. OSM data is licensed under the Open Data Commons Open Database License (ODbL). You are free to use, copy, distribute or adapt these data, as long as you credit OpenStreetMap and its contributors.

## Usage

There are 2 ways to import OSM data :

- **Direct import of OSM xml datafile** : you can grab xml using the export tool of the main OSM webamp interface (www.openstreetmap.org)

  ![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/bgis_menu_osm_import_file.jpg)

  If the scene is not yet georeferenced then data will be reprojected into the right UTM zone.

- **Using the Get OSM operator to querying data directly from Blender** : this operator is only available if the scene is already georeferenced, for example by using *basemaps* addon beforehand. The extent of the request is defined by the current selected object or by the current 3d view extent if there is no selectino and the view is set to top orthographic.

  ![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/bgis_menu_osm.jpg)

  Requesting data relies on third party servers running an [Overpass API instance](https://wiki.openstreetmap.org/wiki/Overpass_API). Taking this into consideration, the functionality can be broken at any time (server closed, in maintenance or overloaded), and can fails due to any network issue (no internet, instable connexion, proxy of firewall missconfiguration).

  The overpass server endpoint url can be setup in the addon preferences :

  ![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender28x/images/osm_overpass_servers.jpg)


## Operator options

Importer allows to filter features by type (node, way or area) and by tags :

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_op_props.jpg)


It's possible to edit the list of filter tags available by default

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_tags_prefs.jpg)



Standard import will create one mesh for each feature type and filter tag combinaison :

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_outliner.jpg)


These meshes contains vertex group to retrieve features names, tags and relations :

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_vertex_groups.jpg)

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_vertex_group_select.jpg)


It's also possible to sperate each feature into distinct objects, but keep in mind that Blender is not designed to handle hundreds of objects...

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_outliner_separate.jpg)


In this case, relations will be transpose into groups :

![](https://raw.githubusercontent.com/wiki/domlysz/blenderGIS/Blender27x/images/osm_relations_groups.jpg)
