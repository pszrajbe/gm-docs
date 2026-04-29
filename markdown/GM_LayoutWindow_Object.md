# LayoutWindow Object

### Description

The **LayoutWindow** object represents a single window object containing
a DraftView display. The method and properties for this object control
and return information about the window and extend the automation of the
underlying RAD objects. The method for the **LayoutWindow** object
provides the following control:

- Activate the window.

The properties for the **LayoutWindow** object provide the following
controls and information for the underlying RAD objects:

- Set or return the window size, position, and visibility.
- Set or return the caption.
- Set the window state (normal, collapsed, or maximum).
- Extend the automation of the underlying RAD objects.
- Return the window type.

### Remarks

Use the **Document.CreateLayoutWindow** method to create a
**LayoutWindow** object. Use the **Document.DeleteLayoutWindow** method
to delete a **LayoutWindow** object. Use the
**Application.Windows.Item** method or the
**Application.Document.Windows.Item** method to reference a layout
window.
