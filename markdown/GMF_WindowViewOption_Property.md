# WindowViewOption Property

### Description

The **WindowViewOption** property sets the view option on the *Queuing
Map Window*. The *gmqeCenterAtCurrentScale* option lets you navigate
through the queue and maintain the view scale in the *Queuing Map
Window*. The *gmqeFitAndZoomOut* option honors the zoom out setting
(which has a default value of 105) during queue navigation. The item is
centered and zoomed out to the defined zoom-out percentage. Both of
these settings work similarly to the map window property settings of
*Center at current scale* and *Fit and zoom out*.

### Syntax

object.**WindowViewOption**

### Elements

**object**

Required. The **GMQueuedEditControl** object.

### DataType

Read-Write enum

### Remarks

This property is required. The default value is *gmqeFitAndZoomOut*. The
possible values are:

- *gmqeCenterAtCurrentScale* (1)
- *gmqeFitAndZoomOut* (2)
