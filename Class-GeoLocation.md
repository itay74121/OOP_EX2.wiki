## Fields in the Class

* private double x - the X coordination
* private double y - the Y coordination
* private double z - the Z coordination

## Constructors Summary

* public GeoLocation(double x, double y, double z) - geo location constructor

## Methods Summary

* private void setX(double x) - set x location
* private void setY(double y) - set y location
* private void setZ(double z) - set z location
* public boolean equals(Object obj) - check if 2 obj have the same geo location

## examples of use of the class 

#examples for creating a GeoLocation object 
GeoLocation l1 = new GeoLocation(1,1,1); // create a geolocation for (1,1,1)
GeoLocation l2 = new GeoLocation(2,2,2); // create a geolocation for (2,2,2)
l1.distance(l2); // calculates the distance between l1 and l2

