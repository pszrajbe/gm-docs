##### Terminology {#t183108 .heading5}

The following definitions are useful in working with **Functional
Attributes**:

**Composite Polygon**---A geometry storage mechanism.  In GeoMedia
Professional, you can have an area feature that is made up of multiple
lines and/or arcs connected to form a closed area.  A composite polygon
is used to represent this situation.

**Composite Polyline**---The same as a composite polygon except that it
does not close on itself to form an area feature.

**Geometry Type**---Every feature class in GeoMedia Professional has a
geometry type.  That type can be a Point, Line, Area, or Compound.
 Whereas a point, line, or area feature class can only contain point,
line, or area features respectively, a compound feature class can
contain any combination of point features, linear features, or area
features.  Additionally, a feature class can also be of geometry type
Text, Image, or None.

**Geometry Collection**---A geometry storage mechanism for representing
pieces of unconnected geometry within a single feature.  It does not
appear overtly in the user interface except in the **Geometry
Information** command and in miscellaneous messages related to placement
and editing commands.  It is used to handle discontiguous features that
have many unconnected pieces, like the islands of Hawaii for example,
where a single feature -- in this case Hawaii -- is made up of several
unconnected pieces of geometry.  Sometimes it is possible that you will
have a collection of features with connected geometry because of the way
it was served up to the software from the native data store.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Information on Functional Attributes](131904.htm){target="_self"}    |
|                                                                       |
| [Expression Function                                                  |
| Packages](ExpressionFunctionPackagesNew.htm){target="_self"}          |
|                                                                       |
| [Functional Attribute Information](182681.htm){target="_self"}        |
|                                                                       |
| [Functions](183109.htm){target="_self"}                               |
|                                                                       |
| [Expression Function List](183114.htm){target="_self"}                |
+-----------------------------------------------------------------------+
