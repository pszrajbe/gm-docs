# DataWindow Object

### Description

The **DataWindow** object represents a single window object containing a
Data View display. Methods and properties for this object control and
return information about the window and extend the automation of the
**DataView** object. Methods for the **DataWindow** object provide the
following controls:

- Activate the window.
- Close the window.

Properties for the **DataWindow** object provide the following controls
and information for the Data View window:

- Set the window size and position.
- Set or return the caption.
- Set the window state (normal, collapsed, or maximum).
- Extend the automation of any **DataView** object that may reside in
  the window.
- Return the window type.

### Remarks

Use the **Document.NewDataWindow** method to create a **DataWindow**
object. Use the **Application.Windows.Item** method or the
**Application.Document.Windows.Item** method to reference a Data View
window.
