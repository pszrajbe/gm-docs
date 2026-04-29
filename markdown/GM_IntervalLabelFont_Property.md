# IntervalLabelFont Property

### Description

The **IntervalLabelFont** property sets or gets the font for the
interval labels. This property is a pointer to a system font.

### Syntax

object.**IntervalLabelFont**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read-only Object

### Remarks

The font can be any font available on your system. To set the
**IntervalLabelFont** property, specify the font by its name (enclosed
in double quotation marks). For example, set the interval label font to
Arial as follows:

Dim CaptionFont As New StdFont

With CaptionFont

.Bold = True

.Italic = False

.Size = 12

.Name = "Arial"

End With

Set GMScaleBar.CaptionFont = CaptionFont
