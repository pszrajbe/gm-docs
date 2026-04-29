# GeometryObject Object

### Description

A **GeometryObject** object is an item in the **DisplayedObjects**
collection that contains spatial geometry.

Methods and properties of the **GeometryObject** return information
about the displayed object. Methods provide the following information:

- The locate point of the geometry object
- A Boolean value indicating if two geometry objects reference the same
  record in a record set

Properties provide the following information:

- The **GMRecordset** object pertaining to the geometry object
- The bookmark within the record set pertaining to the geometry object
- The geometry field name of the record within the record set pertaining
  to the geometry object

### Remarks

GeometryObject objects are not creatable. Instead, add them to the
[**DisplayedObjects**](VI_DisplayedObjects_Object.htm) collection from a
[**LocatedObjectsCollection**](VI_LocatedObjectsCollection_Object.htm)
object (which a method populates). The displayed objects collection can
be either a Map View highlighted objects collection or a Map View
selected objects collection.

Call the **GeometryObject** object methods and properties by extending
them to the **HighlightedObjects** or **MapViewSelectedObjects**
properties of the **Map** **View** object (by using the **Item**
method). For example, the following example calls the
**GeometryFieldName** method for the **GeometryObject** object:

Dim FieldName As String

FieldName = Mapview.HighlightedObjects.Item(2).GeometryFieldName

\- Or -

Dim FieldName As String

FieldName = Mapview.HighlightedObjects(2).GeometryFieldName
