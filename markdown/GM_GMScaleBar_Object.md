# GMScaleBar Object

### Description

The **GMScaleBar** object (control) provides the ability to graphically
display a scale bar by defining various properties such as the style,
number of intervals, interval length, and so forth. The **GMScaleBar**
object represents a single scale bar. Scale bar characteristics are read
and controlled through properties for the **GMScaleBar** object.

The **GMScaleBar** object allows you to drop the control into a
container and to set the available properties in order to create custom
scale bars. You can choose from a list of 7 display styles for the scale
bar and then customize the display by modifying additional properties.
You must indicate the length in ground units that an interval on the
scale bar represents, and you must indicate the conversion factor from
that ground unit to meters. The number of intervals displayed can be
user-defined or, when used in connection with the GeoMedia map window or
layout window, can be automatically calculated by the scale bar control.
The position of the interval labels and unit label, as well as font and
color characteristics, can also be defined.

The **GMScaleBar** control provides an automatic upgrade of existing
controls that have been persisted prior to version 5.2. When older
versions of the control are read from their persistence, the properties
that have been added in version 5.2 will have default values assigned.
The default values are discussed below. Upon save, the new version of
the scale bar will be written.

------------------------------------------------------------------------

**Note**: Some properties, such as the block fill colors, only apply to
bar-style scale bars. Therefore, they are not applicable to rule-style
scale bars.

------------------------------------------------------------------------

The following illustration shows the parts of a scale bar that are
controlled through automation.

![](GM_00000001.gif){border="0" vspace="0" hspace="0"}

### Remarks

The GMScaleBar object is the minimum rectangular area enclosing the
caption, unit name, interval labels, and the scale bar (bar or ruler).
