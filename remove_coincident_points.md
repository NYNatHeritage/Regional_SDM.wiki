This script (1b_removeCoincidentBackgroundPts.R) does the following:

1. loads the polygon data set, buffers it by a certain amount (30 m)
1. loads the random background points, checks for any background points within the buffered presence polygons
1. removes those background points
1. writes out this new version of background points with the filename attributed with "_clean" on the end. 