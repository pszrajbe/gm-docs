# AutoPanService Object

### Description

The **AutoPanService** object provides automation for automatically
panning the Map View display. This action occurs whenever the cursor
moves within a defined zone. The effects of autopanning are that
whenever the cursor is within a defined distance from a window edge, the
contents of the window shift away from the cursor. This reveals portions
of the detail that were previously past the extents of the view.

The **AutoPanService** object requires configuration (through its
properties) before panning can occur. It also requires a call to a
panning method to execute the pan. The **AutoPanService** object
automatically knows in which direction to pan based on the cursor
position.

Properties for the **AutoPanService** object provide the following:

- Set the auto pan zone size. This is the size of the region within the
  window in which autopanning can occur.
- Set the step size parameters. These parameters include automatic
  calculation of step size, response to cursor as it nears the window
  edge, and amount of display shift to perform for each pan.
- Set the resampling interval. This is an interval for repeating a pan
  when the cursor is stationary in the auto pan zone.
- Accepts a define **LinearStyle** object with which to render the auto
  pan zone. The **AutoPanService** creates a default object if one is
  not applied.
- A pointer to the **GMMapview** object for the view to pan.

Methods for the **AutoPanService** object provide the following actions:

- Pan the view.
- Display the auto pan zone. This method displays a rectangular box
  depicting the auto pan zone.

### Remarks
