# Type Property

### Description

The **Type** property specifies whether the **ColorScheme** object is a
collection of random colors or a collection of progressive colors (such
as a progression of dark to light reds). This property is specified by
setting it to the name or value of a Color Scheme constant. Select the
**Constant** button for a list of applicable constant names and values.

### Syntax

object.**Type**

### Elements

**object**

Required. The **ColorScheme** object.

### DataType

Read-write long

### Remarks

The **Type** property designates whether the colors for the
**ColorScheme** object are non-related and random or related and
progressive. This property does not control or change the colors to fit
the type. Instead, it is used for locating a color scheme of the desired
type.

Colors are controlled by the array of Long color values assigned to the
**ColorScheme** object through the **Colors** property. Therefore, a
collection of random colors designated as a rotate-type color scheme is
interpreted as a collection of progressive colors despite its actual
values.
