## Process polygon data to prepare for modeling

See the assumptions page for more info about how EO polys should be prepared before this step


need to add this into the R script.

1. check to make sure the needed columns are present and filled in appropriately

Next use an R script to do this:

1. explode multi-part polys to single-part

1. calculate area for each polygon, calculate how many points to put in each polygon

1. apply multipliers to the points-in-polygons based on Representational Accuracy, increasing the number of points for high-precision polys, decreasing the number of points for low-precision polys. 

1. create random points in each polygon (GRTS is good because the pts are spatially balanced).
