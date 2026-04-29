# MapWindow Object

### Description

The **MapWindow** object represents a single window object containing a
Map View display. Methods and properties for this object control and
return information about the window and extend the automation of objects
which may exist within the window (such as a North Arrow). Methods for
the **MapWindow** object provide the following controls:

- Activate the window.
- Close the window.
- Set the mouse cursor and restrict/release the mouse pointer to/from
  the workspace area.

Properties for the **MapWindow** object provide the following controls
and information for the Map View window:

- Set the window size and position.
- Set or return the caption.
- Set the window state (normal, collapsed, or maximum).
- Extend the automation of any **Mapview**, **NorthArrow,** or
  **ScaleBar** object that may reside in the window.
- Return the window type.

### Remarks

Use the **Document.NewMapWindow** method to create a **MapWindow**
object. Use the **Application.Windows.Item** method or the
**Application.Document.Windows.Item** method to reference a Map View
window.
