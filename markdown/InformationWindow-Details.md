##### Information Window in Edit Window {#t371129 .heading5}

### Overview {#overview .heading3}

The **Information window** contains statistics on the dimensions and
characteristics of a grid layer. It can be accessed by clicking
Information ![](o367629.png){#f367629
.hgdalloutputslinkedgeomediatemplate height="22" width="23" vspace="0"
hspace="0" align="bottom" border="0"} on the [Edit
Window](editwindow-details.htm "Edit"){#h367599 .jumptemplate
target="_self"} toolbar.

The Information window can also be opened by choosing
**[Information](information-details.htm "Layer Information Window"){#h367436
.jumptemplate target="_self"}**, and selecting a layer, or by choosing a
layer in the [Study Area
list](list-detailssa.htm "Study Area List"){#h367618 .jumptemplate
target="_self"}, displaying the context menu and choosing
**Information**.

### The Information Window Displays {#the-information-window-displays .heading3}

  ------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Item                     Description
  **Source type**          Whether the file is permanent (that is, saved) or temporary (that is, new and unsaved)
  **Type**                 Whether the cell values are of [fixed point](glossary.htm#o368992 "Fixed-Point Number"){#h369053 .jumptemplate target="_self"} or [floating point](glossary.htm#o368993 "Floating-Point Number"){#h369054 .jumptemplate target="_self"}.
  **Rows**                 Number of rows in the grid layer.
  **Columns**              Number of columns in the grid layer.
  **Zones**                Number of [zones](glossary.htm#o368999 "Zone"){#h369018 .jumptemplate target="_self"} (unique values) in the grid layer.
  **Cells**                Number of cells that make up the grid layer (equal to the number of rows multiplied by the number of columns).
  **Minimum value**        The minimum value of the selected layer.
  **Maximum value**        The maximum value of the selected layer.
  **Standard deviation**   The standard deviation of all of the non-VOID values in the selected layer which is calculated using sqrt(sum((All Values -- Mean) \^ 2)).
  **Mean**                 The mean value of all of the non-VOID values in the selected layer.
  **Sum**                  The sum of all non-VOID values of the selected layer.
  **Location**             Directory path to where the grid layer is stored on disk.
  **Grid layer origin**    The starting values from which row and column positions are counted on the rulers
  **Cell resolution**      The number of units (mm, cm, m, km, in, ft, or mi) of real-world distance that are represented by the width of one grid cell. For example, if a grid cell represents a square of real-world space 122.45m x 122.45m, then the cell resolution is 122.45 meters. Grid layers take their resolution from the cell resolution of the [Study Area](StudyArea.htm "Study Area"){#h367428 .jumptemplate target="_self"} to which they belong.
  **Data units**           The data units of the grid layer are displayed in, and can also be changed using the Information window. To change data units, click on the drop-down list next to the **Data Units** heading and select the appropriate units. \"None\" indicates that the data values do not represent spatial measurements, or are unknown.
  **Azimuth**              The compass bearing which the top edge of the grid layer faces. Grid layers must have the same azimuth to be used together in a command.
  ------------------------ -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
