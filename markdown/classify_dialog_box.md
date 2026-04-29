## Classify Dialog Box {#t132967 .heading2}

Allows you to specify information about the classifications for a [Range
Thematic](range_thematic_options.htm "Range Thematic Options"){#h131085
.jumptemplate target="_self"} legend entry.

### Dialog Box Options {#dialog-box-options .heading3}

**Classification technique**

Allows you to select one of the standard range methods:

- **Equal Count**: Distributes the same number of records into each
  range.
- **Equal Range**: Divides the ranges up equally and distributes the
  values into each range.  This is the default selection.  Selection of
  this method enables the **Begin value** and **End value** text boxes.
   The ranges created will be limited within these values.
- **Standard Deviation**: Computes the standard deviation of all values
  and applies it to the number of ranges.

**Number of ranges**

Allows you to type or select the number of ranges you want to use to
create the thematic display.  The default number of ranges is four, and
the minimum number of ranges is two.  The drop-down list contains
numbers from 2-20.  Numbers exceeding 20 must be typed in.

**Statistics** button

Opens the
[Statistics](statistics_dialog_box.htm "Statistics Dialog Box"){#h132968
.jumptemplate target="_self"} dialog box so you can review various
statistical properties of the data set. The information in the
**Statistics** dialog box is read-only.

**Begin value/End Value**

Displays the beginning and ending value for the **Equal Range**
classification technique. (These text boxes are disabled for other
classification techniques.)  The initial values in these fields
represent the minimum and maximum values of the attribute.  If changed,
the range calculations will use these values as the minimum and maximum
value.  The **Begin value** cannot be greater than or equal to the **End
value**.
