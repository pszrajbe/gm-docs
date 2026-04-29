# GeometryStorageService Object

### Description

The **GeometryStorageService** object converts geometric data between a
geometry object (such as a **LineGeometry**) and a GDO geometry blob (a
byte array). When converting from a geometry object to a geometry blob,
it provides the optional capability to enter the blob directly into a
**GRecordset**.**GField** of type = *gdbSpatial* in a **GDO GDatabase**
object. When creating a geometry object, it provides the optional
capability to pull the geometry blob directly from such a
**GRecordset**.**GField**.
