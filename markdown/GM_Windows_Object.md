# Windows Object

### Description

The **Windows** object is a collection of window objects. A window
object can be a **MapWindow** object, a **DataWindow** object, or a
**LayoutWindow** object. The **Windows** collection methods and
properties provide the following controls and information:

- Arrange the windows in the display (cascade or tiled).
- Return a count of all **Window** objects in the collection.
- Point to and extend the automation of any **Window** object in the
  collection.

### Remarks

Create the initial window, which is a Map View window, with the
**Application.[New](GM_New_Method.htm)** method. Create additional
windows, either Map View or Data View windows or the LayoutWindow with
the **Application.Document.[NewMapWindow](GM_NewMapWindow_Method.htm)**,
**Application.Document.[NewDataWindow](GM_NewDataWindow_Method.htm)**,
or **Application.Document.CreateLayoutWindow** method, respectively.
