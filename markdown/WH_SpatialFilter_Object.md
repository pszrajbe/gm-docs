# SpatialFilter Object

### Description

The **SpatialFilter** object provides spatial criteria automation for
filtering feature data. This criteria is typically applied to
connections and originating pipes to include or exclude recordset data.

Properties for the **SpatialFilter** object provide the following
controls and information:

- Assign the geometry object used to restrict feature data.
- Assign the spatial operator used to define the relationship between
  feature data and the geometry object.
- Set or get the name of the **SpatialFilter** object.

The **SpatialFilter** object requires a geometry object and a spatial
operator to define the filter. The geometry object (such as a
**PolyLine** object) is created and defined first, and then it is
assigned to the **SpatialFilter** object. This object determines the
geometric boundaries to which the feature data relates.

The spatial operator determines how the feature data relates to the
geometric boundaries. For example, the spatial operator may limit the
feature data to only those features that intersect the geometric
boundary.

### Remarks

The **SpatialFilter** object can be created with the **CreateObject**
method or through the **SpatialFilters**.**Add** method. Once the
**SpatialFeature** object is created, it must be defined through its
properties. At minimum, the geometry object, name, and spatial operator
must be assigned.
