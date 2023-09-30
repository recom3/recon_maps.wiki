1. Export osm file from OpenStreetMap site
2. Open osm file with QGIS program

Select lines from Layers (normally left bottom screen - Layers)
Go to Process menu > Toolbox (CTRL + ALT + T)
Now extract all the pistes from the layer to a new layer, in Toolbox > Vectorial selection > Extract by expression, use this expression:
regexp_match( "other_tags",'piste')>0

Now a temp layer is created with all the pistes. Convert it to permanent, right clicking in it and saving to file piste.shp