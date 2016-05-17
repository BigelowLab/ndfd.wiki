##### List points in subgrid

Retrieve the locations of points within a bounding box [x0,y0,x1,y1].  Resolution can be specified in km units.

```R
library(ndfd)
my_list <- list_this('points_in_subgrid', listLon1 = -72, listLon2 = -63, listLat1 = 39, listLat2 = 46, resolutionList =20)
X <- NDFD(my_list)
# Reference Class: "NDFDRefClass"
# [ no head element ] 
# [ no data element ] 
# [ has latLonList element ] 
#   Reference Class: "DWMLLatLonListRefClass"
#    locations (head and tail):
#         lat        lon
# 1 39.008394 -71.990669
# 2 39.139234 -71.961769
# 3 39.269988 -71.932797
# 4 39.400657 -71.903753
# 5 39.531239 -71.874636
# 6 39.661734 -71.845447
#            lat        lon
# 2555 45.403962 -63.198672
# 2556 45.528282 -63.156282
# 2557 45.652481 -63.113782
# 2558 45.776558 -63.071170
# 2559 45.900512 -63.028446
# 2560 46.024344 -62.985609
```

The locations can be extracted as a data.frame or as a query string suitable for a 'query_multipoint'.

```R
loc_as_data_frame <- X$latLonList$get_location(form = 'numeric')
str(loc_as_data_frame)
# 'data.frame':	2560 obs. of  2 variables:
#  $ lat: num  39 39.1 39.3 39.4 39.5 ...
#  $ lon: num  -72 -72 -71.9 -71.9 -71.9 ...

loc_as_query_string <- X$latLonList$get_location(form = 'as_is')
str(loc_as_query_string)
#  chr "39.008394,-71.990669 39.139234,-71.961769 39.269988,-71.932797 39.400657,-71.903753 39.531239,-71.87..."
```