## Pre-modeling assumptions

At this point we are assuming that:

1. Environmental data are prepared, converted to R's native raster format and saved in one folder that is accessible to R.   
 * A script for writing geoTiffs to native R format grids is in this repository (preproc_writeNativeRrasters.R). A single environmental variable raster seems to be about 26 GB in native R format!
 * A script for making a brick is also in this repository (preproc_makeABrick.R). Tim has explored the possibility of using a raster brick and it looks a bit gnarly. Converting nine grids to a single brick gives us a file that is 236.4 GB in size. It seems we may want to stick with a raster stack instead. 

1. EO polygon data have been screened by a person. Polygon data should have these things:
 * a column designating representational accuracy (RA) of each polygon. RA entries should taken from this list: `"very high", "high", "medium", "low", "very low"`
 * a column designating the species scientific name (SNAME)
 * a column designating EO_ID. Note that these can repeat among states and they need to be unique, so appending them with a state code may be necessary. I've created a text field named EO_ID_ST and records look like this: "NJ_2345", "MA_1357"
 * no overlapping polygons (use topology tools in GIS to check and merge/remove dups - especially a problem with principle-sub relationships). 
 * current code will handle multi-part polys so you don't need to worry about that

1. A set of background random points are prepared and attributed
 * this could be the same for all of us. Kirsten and Amy have talked about avoiding using training points near the very edges of our study area, so it may be most consistent for us to have a single data set with this rule applied and shared among all of us. 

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
 * knitr
 * xtable

1. You'll also need to install MikTeX in order to get the metadata to export to pdf. Installation info here:
 * http://miktex.org/
 * You can use other TeX compilers, but this is one of the most popular for windows. 