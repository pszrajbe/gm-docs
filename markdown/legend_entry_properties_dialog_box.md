## Legend Entry Properties Dialog Box {#t130975 .heading2}

This dialog box, which is accessed by double clicking a style icon for
an entry in the legend or from the
**[Legend](legend_right_mouse_menu.htm "Legend Right-Click Menu"){#h130976
.jumptemplate target="_self"}** [right-click
menu](legend_right_mouse_menu.htm "Legend Right-Click Menu"){#h130976_2
.jumptemplate target="_self"}, allows you to define how a feature is
represented in the map window by editing an existing legend entry.  The
options and fields on this dialog box vary depending on the style of the
selected legend entry.

If WMS legend entries have been added by the **Add WMS Legend Entry**
command, this dialog box contains the WMS Legend Entry Control that lets
you edit the WMS legend entries. For more information on this control,
see the [Add WMS Legend Entry Dialog
Box](Add_WMS_Legend_Entry_DB.htm "Add WMS Legend Entry Dialog Box"){#h289291
.jumptemplate target="_self"} topic.

### Dialog Box Options {#dialog-box-options .heading3}

**Type**

Shows the type of legend entry that has been selected and allows you to
change the type of display for the legend entry or to edit the current
style characteristics of a legend entry.  Following are the types:

- **Standard** - Symbolizes the feature with a style. This type is a
  single legend entry with no hierarchy that has a style, record, and
  geometry field name all used together to display data.  For more
  information on the fields and options available on the dialog box for
  this thematic type, see the [Select Style Dialog
  Box](select_style_dialog_box.htm "Select Style Dialog Box"){#h130970
  .jumptemplate target="_self"} topic.
- **Range Thematic** - creates a specified set of range classes, each
  with their own style.  It does so by adding appropriate properties to
  the legend entry and structuring it in a two-level hierarchy, where
  each sub-legend entry represents a discrete range.  Each leaf legend
  entry represents rows with a specific range of values for the selected
  attribute.  Every leaf legend entry is associated with a style.
  Typically, the sub-legend entries are formatted using a color
  scheme. For more information on the fields and options available on
  the dialog box for this thematic type, see the [Range Thematic
  Options](range_thematic_options.htm "Range Thematic Options"){#h131085
  .jumptemplate target="_self"} topic.
- **Unique Value Thematic** - Creates a specified set of value classes,
  each with their own style.  It does this by adding appropriate
  properties to the legend entry and structuring it in a two-level
  hierarchy, where each sub-legend entry represents a thematic class
  based on a unique value.  Each leaf legend entry represents rows with
  a specific value for the selected attribute.  Every leaf legend entry
  is associated with a style.  Typically, the sub-legend entries are
  formatted using a color scheme.  For more information on the fields
  and options available on the dialog box for this thematic type, see
  the [Unique Value Thematic
  Options](unique_values_dialog_box.htm "Unique Value Thematic Options"){#h130962
  .jumptemplate target="_self"} topic.
- **Bar Chart** - Symbolizes the feature with a bar chart style.  A
  single legend entry is created with the display representing the
  distribution of the values of the attributes in the records.
  Sub-legend entries are created that are graphical user interface only
  to represent the color of the attributes that define the bar chart.
  For more information on the fields and options available on the dialog
  box for this thematic type, see the [Bar Chart
  Options](608350.htm "Bar Chart Options"){#h609849 .jumptemplate
  target="_self"} topic.
- **Pie Chart** - Symbolizes the feature with a pie chart style.  A
  single legend entry is created with the display representing the
  distribution of the values of the attributes in the records.
  Sub-legend entries are created that are graphical user interface only
  to represent the color of the attributes that define the pie chart.
  For more information on the fields and options available on the dialog
  box for this thematic type, see the [Pie Chart
  Options](608351.htm "Pie Chart Options"){#h609850 .jumptemplate
  target="_self"} topic.

**Preview sample**

Portrays a representative example of the selected type.

**Apply**

Click to update the specified legend entry based on the settings defined
on the dialog box.
