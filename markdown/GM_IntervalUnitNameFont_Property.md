# IntervalUnitNameFont Property

### Description

The **IntervalUnitNameFont** property sets or gets the font for the
caption. This property is a pointer to a system font.

### Syntax

object.**IntervalUnitNameFont**

### Elements

**object**

Required. The **GMScaleBar** object.

### DataType

Read/Write Object

### Remarks

The font can be any font available on your system. To set the
**IntervalUnitNameFont** property, specify the font by its name
(enclosed in double quotation marks). For example, set the interval unit
name font to Arial as follows:

Dim CaptionFont As New StdFont

With CaptionFont

.Bold = True

.Italic = False

.Size = 12

.Name = "Arial"

End With

Set GMScaleBar.IntervalUnitNameFont = CaptionFont
