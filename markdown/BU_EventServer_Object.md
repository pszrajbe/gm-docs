# EventServer Object

### Description

The **EventServer** object listens to a single or multiple Map Views for
window, keyboard, and mouse events occurring in the active Map View. The
**EventServer** object has no exposed methods and properties. Instead,
it recognizes events occurring in a Map View and processes them
according to an **EventControl** object. Therefore, the **EventServer**
object must be associated with the Map View(s) before events occurring
in the Map View(s) can be recognized and processed.

The **EventService** object is created through the **CreateObject**
method and is then associated with a **GMMapView** object. Association
is through the **AddMapView** method of an **EventControl** object. The
same method can be used to associate additional Map Views with the
**EventService** object. Associations can also be broken by using the
**EventControl**.**RemoveMapView** method.

### Remarks
