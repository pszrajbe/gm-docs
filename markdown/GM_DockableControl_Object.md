# DockableControl Object

### Description

The **DockableControl** object represents a single dockable, modeless
window that wraps an ActiveX control. The window can be docked to the
top, bottom, left, or right of the main GeoMedia window frame. It can
also be undocked and floated in its own mini-frame window. The
**DockableControl** object can be shared between clients by appending
the object to the **DockableControls** collection.

Properties for the **DockableControl** object provide the following
information and controls:

- Get the ProgID of the ActiveX control.
- Get/Set the Caption of the dockable control window.
- Get the control object that the dockable control window wrappers.
- Specify whether the dockable control window is visible and resizable.
- Specify whether the dockable control window should be stretched to
  match the height or width of the MDI client area.
- Specify whether the dockable control window should persist all
  properties.
- Set or return the top, left, width, and height of the dockable control
  window.
- Return a pointer to the **Application** object and to the parent
  object.

### Remarks

------------------------------------------------------------------------

Note: Register the dockable control using regsvr32.exe.

------------------------------------------------------------------------

Use the **Application.NewDockableControl** method to create a
**DockableControl** object. The contents of the dockable control window
is set by the automation client by specifying the ProgID of the ActiveX
control for which the window wraps. The **DockableControl** object has
no knowledge of the controls's exposed automation or fired events.

The **DockableControl** object provides access to the control object
that it wrappers. This allows clients to navigate to the subcontrols
within the control. They can receive fired events from within the
control by using VB5.0's \"Dim WithEvents\" capability. The clients are
responsible for the enabling and disabling of the wrappered control
and/or any sub-controls. The clients can choose to persist information
about the dockable control window in the registry (on a per user basis);
but if they need to persist any control specific information in the
registry, they will be responsible for it.

The following are some considerations for controlling dockable controls
through automation:

- Set the **BackStyle** property to transparent. This allows the
  framework to handle click events in the 'gray area' of the control and
  allows for better drag and drop operations. Also, if any sub-controls
  within the control support such a property, then its background should
  also be set to transparent.
- The first sub-control within the control should start from position 0,
  0 (**Left** and **Top** properties = 0). This is because the initial
  size (and in the cases where the dockable control is not resizable,
  the only size) of the dockable control is measured by calculating the
  cumulative window rectangle of all of its sub-controls. If the first
  sub-control does not start from position (0,0), then the dockable
  control is not completely visible.
- For some controls (such as the Label and Toolbar), placing the first
  control at position 0, 0 may not return the correct window rectangle.
  Instead, it may cause the control height or width to be not calculated
  properly. For these controls, place a frame of the exact size as the
  control, delete its caption, change its style to be borderless, and
  then place the control on top of the frame. This allows for correct
  calculation of the dockable control size.
