Welcome to the ndfd wiki!

#### Handy Links
[RESTful API](http://graphical.weather.gov/xml/rest.php)

[DWML Elements](http://graphical.weather.gov/xml/docs/elementInputNames.php)

[DWML Design](http://graphical.weather.gov/xml/mdl/XML/Design/MDL_XML_Design.pdf)

#### Retrieving information

**Listing resources** with `list_this(...)` 

Listing involves retrieving the locations where data may be available.  The table below shows an (incomplete and) brief tally of what you can list and the location and resolution info you must provide.

![list-resources](https://github.com/BigelowLab/ndfd/blob/master/inst/images/ndfd-list.png)

```R
# list the data locations within a bounding box
library(ndfd)
my_list <- list_this('points_in_subgrid', listLon1 = -72, listLon2 = -63, listLat1 = 39, listLat2 = 46, resolutionList =20)
my_list
# [1] "listLon1=-72.00000&listLon2=-63.00000&listLat1=39.00000&listLat2=46.00000&resolutionList=20.00000"

X <- NDFD(my_list)
```

**Retrieving data** with `query_this(...)`

![retrieve-data](https://github.com/BigelowLab/ndfd/blob/master/inst/images/ndfd-query.png)

#### What comes back?

`NDFDRefClass` has three elements...

+ head

+ data

+ latLonList

