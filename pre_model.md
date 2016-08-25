## Pre-modeling assumptions

At this point we are assuming that:

1. Environmental data are prepared, converted to R's native raster format and saved in one folder that is accessible to R. We need to explore the possibility of using a raster brick with our large data sets. Otherwise we'll use a raster stack.
 * A script for writing geoTiffs to native R format grids is in this repository (preproc_writeNativeRrasters.R). A single environmental variable raster seems to be about 26 GB in native R format!
 * A script for making a brick is also in this repository (preproc_makeABrick.R). I had trouble using it with a few of the tiffs. 

1. EO polygon data have been screened by a person and have
 * a column designating representational accuracy (RA) of each polygon. RA entries should taken from this list: `"very high", "high", "medium", "low", "very low"`
 * a column designating the species name (SNAME)
 * a column designating EO_ID. Note that these can repeat among states and they need to be unique, so appending them with a state code may be necessary. I've created a text field named EO_ID_ST and records look like this: "NJ_2345", "MA_1357"
 * no overlapping polygons (use topology tools in GIS to check and merge/remove dups - especially a problem with principle-sub relationships). 
 * current code will handle multi-part polys so you don't need to worry about that

1. A set of background random points are prepared and attributed
 * this could be the same for all of us

1. You have these R packages installed
 * RSQLite
 * ROCR
 * vcd
 * abind
 * foreign
 * randomForest
 * spsurvey
 * sp
 * rgdal
 * raster