# DisplayedObjects Object

### Description

Note: DisplayedObjects is not public as a separately instantiable class.
Although the **DisplayedObjects** collection is not a creatable object,
it is created as instances of other objects (for example,
**Mapview.HighlightedObjects** and **Maview.MapviewSelectedObjects** are
instances of a **DisplayedObjects** collection).

The **DisplayedObjects** collection object contains selected or
highlighted objects within a Map View. This collection object provides
methods and properties to control and return information about the
objects in the Map View selected objects collection or highlighted
objects collection. The methods provide the following controls:

- Add an object to or remove an object from the collection.
- Clear all objects from the collection.
- Return the range of all objects in the collection.
- Set the display color for the objects in the collection.
- Determine if a specified object is currently in the collection.

There is one property for the **DisplayedObjects** collection object.
This property returns the number of objects currently in the collection.

### Remarks

The methods and properties for the **DisplayedObjects** collection
object extend to the **HighlightedObjects** property or the
**MapviewSelectedObjects** property of the **Map** **View** object. That
is, the command syntax uses either of these properties; the
**DisplayedObjects** object is not used. For example, call the
**GetRange** method as follows:

Mapview.HighlightedObjects.GetRange X1, Y1, Z1, X2, Y2, Z2

Or

Mapview.MapviewSelectedObjects.GetRange X1, Y1, Z1, X2, Y2, Z2

But Not

Mapview.DisplayedObjects.GetRange X1, Y1, Z1, X2, Y2, Z2

Objects owned by the **DisplayedObjects** collection object are
GMObjects. GMObjects are objects that support the **IsEqual** method.
These objects can include geometry objects, raster objects, and record
objects. The properties and methods extended to an item in the
**DisplayedObjects** collection vary depending on its GMObject type.
