## Advanced Display Settings Dialog Box {#t131785 .heading2}

The **Advanced Display Settings** dialog box, accessed from the
**[Dynamic
Segmentation](dynamic_segmentation_dialog_box.htm "Dynamic Segmentation Dialog Box"){#h131764
.jumptemplate target="_self"}** dialog box, allows you to set the
occurrence, the offset, and the point rotation for the display of the
results of the **Dynamic Segmentation** command.

### Dialog Box Options {#dialog-box-options .heading3}

**Occurrence**

**Compute occurrence value**

Check this box to calculate the occurrence value for the input events.
 This check box is unchecked by default.  When selected, an Occurrence
field is generated and added to the attributes text box.  The field name
is *Occurrence1* by default, but if that name already exists in the
event table, the field name will be *OccurrenceN*, where *N* is the next
available number that results in a valid, non-existent field name.

**Measurement tolerance**

Type a positive measurement tolerance value greater than zero for the
occurrence computation.  The default measurement tolerance value is
0.01, and the default unit of measure is the current LRS unit.  This
text box is enabled only when the **Compute occurrence value** check box
is checked.

**Offset**

**Constant**

Check the **Constant** check box to display the result with a constant
offset; then type the appropriate value in the text box below the check
box.

**Unit**

Select the proper unit of measure for the constant offset.

**Attribute**

Check this box to display the results with an offset from an attribute
field; then select an attribute from the drop- down list below the
**Attribute** check box.

**Scale**

Type the appropriate scale for the offset.

**Unit**

Select the unit of measure for the offset scale.

**Point Rotation**

If the event is of point type, the **Point Rotation** frame will be
enabled.

**Align to LRS**

Check this box to display the result point aligned to the LRS feature.

**Angle**

Check this box to display the result in a fixed angle; then type the
appropriate value in the text box below the **Angle** check box.

**Unit**

Select the appropriate unit of measure for the angle.

**Attribute**

Check this box to display the result in an angle from an attribute
field; then select an attribute from the drop-down list.
