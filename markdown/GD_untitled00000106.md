**Spatial Filter Operator Constants**

Constant Value Meaning

*gdbEntirelyContains* 1 Every point of the geometry is entirely
contained by the SpatialFilter's closure.

***gdbEntirelyContainedBy*** 2 Every point of the SpatialFilter is
contained by the geometry's closure.

***gdbTouches*** 3 At least one point of the geometry's closure is equal
to a point of the SpatialFilter's closure.

***gdbNotTouches*** 4 No point of the geometry's closure is equal to any
point of the SpatialFilter's closure.

***gdbIndexIntersect*** 5 This "coarse overlap" operator is optional. If
implemented, it must return all records that would be returned by
*gdbTouches* but may return additional records, as determined by the
spatial indexing scheme, in the interest of maximizing performance. See
the *gdbIndexIntersect* extended property for more information.

***gdbContains*** 6 Every point of the geometry is contained by the
SpatialFilter's closure. Similar to *gdbEntirelyContains* except that a
geometry will pass the filter even if part of the geometry is coincident
with the filter geometry.
