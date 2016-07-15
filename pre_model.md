## Pre-modeling assumptions

At this point we are assuming that:

1. Environmental data are prepared, converted to R's native raster format and saved in one folder that is accessible to R. We need to explore the possibility of using a raster brick with our large data sets. Otherwise we'll use a raster stack.
 * Scripts for writing geoTiffs to native R format grids and for making a brick are in this repository

1. EO polygon data have been screened by a person and have
 * a column designating representational accuracy of each polygon. RA entries should taken from this list: `"very high", "high", "medium", "low", "very low"`
 * a column designating species code, and perhaps another designating species name
 * no overlapping polygons (use GIS to check and merge). 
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