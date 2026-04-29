# LocatedObjectsCollection Object

### Description

The **LocatedObjectsCollection** object contains all objects found by a
locate method for the **SmartLocateService** object. This collection can
contain geometry objects (objects having a located geometric element) or
raster objects. The **Item** method identifies objects contained in the
**LocatedObjectsCollection** object.

Methods and properties provide controls and return information about
items in the collection. Methods provide the following controls:

- Add objects to and delete objects from the collection.
- Clear all objects from the collection.
- Determine if a specified object is a member of the located objects
  collection.
- Return a pointer to a specific object in the
  **LocatedObjectsCollection** object.

Properties for the **LocatedObjectsCollection** object provide the
following controls:

- Return the number of objects in the collection.
- Specify or return the maximum numbers of objects allowed in the
  collection.

### Remarks

To include objects in the **LocatedObjectsCollection** object, specify
the **LocatedObjectsCollection** object as an argument for the
**SmartLocateService**. method. Therefore, the
**LocatedObjectsCollection** object must exist before using **Locate**
method.

The **Locate** method appends located objects to the specified
**LocatedObjectsCollection** object. Therefore, if unwanted objects
exist in **LocatedObjectsCollection** object, clear all or delete
specific objects before performing a locate operation.

Duplicate objects are not permitted in a
[**DisplayedObjects**](VI_DisplayedObjects_Object.htm) collection (a Map
View selected objects or highlighted objects collection). Therefore, use
the [**IsEqual**](VI_IsEqual_Method.htm) method and the
[**Delete**](VI_Delete_Method.htm) method to identify and eliminate
duplicate GMObjects before adding them to a **DisplayedObjects**
collection. **Note**: Objects owned by the **DisplayedObjects**
collection object are GMObjects. GMObjects are objects that support the
**IsEqual** method. These objects can include geometry objects, raster
objects, recordset objects, and record objects. The properties and
methods extended to an item in the **DisplayedObjects** collection vary
depending on its GMObject type.
