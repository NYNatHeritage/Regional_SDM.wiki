## Pre-modeling assumptions of how data will be ready going into the modeling

Environmental data are prepared (in R's native raster format) in one folder (and possibly in a raster brick) accessible in R. 
* (should we have a script for this and have it as one of the steps?)

EO polygon data have been screened by a person and have
* a column designating representational accuracy of each polygon
* all multi-part polygons exploded to single part polys (we could do this in a script)
* (other stuff from the docs already sent around by Anne?)

A set of background random points are prepared and attributed

(We could list R packages that need to be installed? Python libraries and Python version?)