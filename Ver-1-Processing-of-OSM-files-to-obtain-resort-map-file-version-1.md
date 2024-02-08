1. Export osm file from OpenStreetMap site
2. Open osm file with QGIS program

## Generate Lines

Select lines from Layers (normally left bottom screen - Layers)
Go to Process menu > Toolbox (CTRL + ALT + T)
Now extract all the pistes from the layer to a new layer, in Toolbox > Vectorial selection > Extract by expression, use this expression:
regexp_match( "other_tags",'piste')>0

Now a temp layer is created with all the pistes. Convert it to permanent, right clicking in it and saving to file piste.shp

Create 2 new fileds called GRMN_TYPE and GRMN_TYPE_ and use this expression to fill the second one GRMN_TYPE_:
map_get(hstore_to_map ("other_tags") , 'piste:difficulty')
other_tags is in format hstore (a format common to PostgreSQL and OSM).
  
To update the field use the Field Calculator (abacus button at top of attributes table).  

Now fill GRMN_TYPE with:  
CASE   
WHEN "GRMN_TYPE_" = 'novice' THEN 'GREEN_TRUNK'  
WHEN "GRMN_TYPE_" = 'easy' THEN 'BLUE_TRUNK'  
WHEN "GRMN_TYPE_" = 'intermediate' THEN 'RED_TRUNK'  
WHEN "GRMN_TYPE_" = 'advanced' THEN 'BLACK_TRUNK'  
ELSE 'BLUE_TRUNK'  
END  

Delete the field GRMN_TYPE_

## Generate POI's

Valid GRMN_TYPES recognized by maps app version 1 are:  
SKI_CENTER  
RESTAURANT_AMERICAN  
PARKING  
SCHOOL  
INFORMATION  
BAR  
RESTROOM  
HOTEL  
BANK  

Select points from Layers (normally left bottom screen - Layers) Go to Process menu > Toolbox (CTRL + ALT + T) Now extract all the pistes from the layer to a new layer, in Toolbox > Vectorial selection > Extract by expression, use this expression:
regexp_match( "other_tags",'amenity')>0

Create 2 new fileds called GRMN_TYPE and GRMN_TYPE_ and use this expression to fill the second one GRMN_TYPE_: map_get(hstore_to_map ("other_tags") , 'amenity') other_tags is in format hstore (a format common to PostgreSQL and OSM).  

To update the field use the Field Calculator (abacus button at top of attributes table).  

Now fill GRMN_TYPE with:  
CASE  
WHEN "GRMN_TYPE_" = 'meeting_point' THEN 'SKI_CENTER'  
WHEN "GRMN_TYPE_" = 'restaurant' THEN 'RESTAURANT_AMERICAN'  
WHEN "GRMN_TYPE_" = 'fast_food' THEN 'RESTAURANT_AMERICAN'  
WHEN "GRMN_TYPE_" = 'parking' THEN 'PARKING'  
WHEN "GRMN_TYPE_" = 'parking_entrance' THEN 'PARKING'  
WHEN "GRMN_TYPE_" = 'ski_school' THEN 'SCHOOL'  
WHEN "GRMN_TYPE_" = 'information' THEN 'INFORMATION'  
WHEN "GRMN_TYPE_" = 'bar' THEN 'BAR'  
WHEN "GRMN_TYPE_" = 'cafe' THEN 'BAR'  
WHEN "GRMN_TYPE_" = 'toilets' THEN 'RESTROOM'  
WHEN "GRMN_TYPE_" = 'hotel' THEN 'HOTEL'  
WHEN "GRMN_TYPE_" = 'bank' THEN 'BANK'  
ELSE ''
END   

## Generate Areas

Valid GRMN_TYPES recognized by maps app version 1 are:  
WOODS  
SCRUB  
TUNDRA  
URBAN_PARK  
SKI_RESORT_RECT  

Select areas from Layers (normally left bottom screen - Layers) Go to Process menu > Toolbox (CTRL + ALT + T) Now extract all the pistes from the layer to a new layer, in Toolbox > Vectorial selection > Extract by expression, use this expression:

regexp_match( "landuse",'winter_sports')>0  OR  
regexp_match( "landuse",'forest')>0

Create the new column GRMN_TYPE string(254) and fill it by hand, as there will not be many elements with the types:  
WOODS  
SKI_RESORT_RECT  

## Encrypt shape files to make them ready for Goggles
For that use the source file provided in /src folder.  

Insert the new resort info in  
ReconApps/MapData/resortinfo.db  

For that use the free program:  
DB Browser for SQLite  

## Additional considerations

Maybe is possible to adjust fields to the exact types, so:  
For lines, areas:  
![image](https://github.com/recom3/recon_maps/assets/102611090/b2a99901-3eeb-40be-9a02-3d44d0dbc593)

For points:  
![image](https://github.com/recom3/recon_maps/assets/102611090/3f3b05ef-192e-49e7-a6c7-aa13e834a2a5)

## *Move to other place in order to test

Use in qgis: Toolbox -> Vector Geometry -> Translation

To be able to test the map in your area.

Suppose you are in 5&deg; longitude and the map you have produced is for 6&deg;. Then you have to apply a -1&deg; translation. 

## Still having issues with md5 checksum of the db file

From the code in file AssetDB.java  

`if(!md5Value.equalsIgnoreCase(mMapsFileMD5)) {(...)`

It must be stored the checksum of the db file in the xml file.  


