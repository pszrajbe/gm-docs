# CoordSystemsMgr Object

### Description

The **CoordSystemsMgr** object manages transformation pathways between a
base coordinate system and a set of alternate (typically different)
coordinate systems. It also handles the persistence of this base
coordinate system, the pathways to the alternate systems, and all
objects contained within those pathways. A **CoordSystemsMgr** object
provides access to the base coordinate system through its
**CoordSystem** property. The pathways to alternate systems are
referenced as **AltCoordSystemPath** objects found in the
**AltCoordSystemPaths** collection that is reached as a property of the
**CoordSystemsMgr** object.

### Remarks

In the context of the GeoMedia application framework, the
**CoordSystemsMgr** object referenced from the GeoMedia document
contains the coordinate system for the GeoWorkspace as its base
**CoordSystem** object, and its **AltCoordSystemPath** objects handle
transformations to the coordinate systems of GDO data servers, as well
as other internally used pathways. In the context of GeoMedia WebMap, a
**CoordSystemsMgr** object is used and its base **CoordSystem** object
represents the MapServer coordinate system.
