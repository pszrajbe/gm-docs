### Second Panel - Set Values for INI Keywords {#t121637 .heading3}

Select **GeoMedia Desktop 2023 \> Define Warehouse Configuration File**
from **Start** menu to open the first panel for the **Define Warehouse
Configuration File** utility.  

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}For GeoMedia Viewer, select
**GeoMedia Viewer 2023 \> Define Warehouse Configuration File** from
**Start** menu**.**

Select a data server, and then select **Next** to open the second panel
of the wizard to set values for INI keywords.

### Dialog Options {#dialog-options .heading3}

**Available Keywords List -** Once a keyword in this list is defined
(using the **Add** button), it is moved to the **Selected keywords**
list. Double click an item to simulate the **Add** button click. Single
click an item to display the description for the INI keyword in the
**Description** field. This option is always enabled.

**Description -** Not visible when no item is selected in the list. When
you select an item in the **Available keywords** list or in the
**Selected keywords** list, the description field is displayed.

**Selected Keywords List -** The items in the list are the ones that fit
the following criteria:

- Are designated as a must for the specified data server.
- Were already defined in the INI file that is being edited.
- Were the ones that were added from the Available keywords list.

Double-click an item to simulate the **Remove** button click.
Single-click an item to display the value for the keyword (giving you a
chance to edit) and the description, as illustrated below:

**Add** - Enabled only when an item is selected in the **Available
keywords** list. Click **Add** to open the [Modify Keyword
Value](modify_keyword_value_dialog_box.htm "Modify Keyword Value Dialog"){#h121621
.jumptemplate target="_self"} dialog.

**Remove -** Enabled only when an item is selected in the **Selected
keywords** list. Click **Remove** to remove the item from the **Selected
keywords** list and move it to the **Available keywords** list.

**Reset All** - Reset the dialog to its default parameters (always
enabled).

**Up and Down Arrows -** Select these arrows to order the INI keywords.

**Keyword Value field and the Browse Option** - Visible only when an INI
keyword is selected in the **Selected keywords** list, and its label
will be the same as the selected INI keyword.

There are different kinds of possible keyword values, as follows:

**- The keyword can only have one value**

Examples:

CHARACTER SET:CNS 11643

CACHE FILE:CADcache.csc

CACHE UPTODATE:TRUE \| FALSE

For keywords that do not have a possible list of values, such as in the
first example, a single line textbox is displayed and the **Browse**
button is invisible.

For keywords that do not have a possible list of values and when the
value is a filename, such as in the second example, a single line
textbox is displayed, and the **Browse** button is enabled.

For keywords that have a possible list of values, a drop-down list box
is displayed and the **Browse** button is invisible.

**- The keyword can have many values**

Examples:

COORDINATE SYSTEM:

Table1=\\\\gmds1\\datasets\\arcview\\butler\\b1.csf

Table2=\\\\gmds1\\datasets\\arcview\\butler\\b2.csf

Table3=\\\\gmds1\\datasets\\arcview\\butler\\b1.csf

\[CoordinateSystem\]

FILE=\<.dgn or .csf file\>

\[GRAPHICS\]

ACCESS=\<Access mode\>

PATH=\<local path\>\|EXPIRATION=\<days\>

For these kind of keywords, a multi-line textbox is displayed. The
**Browse** button is enabled if it contains a filename.

Hypertext: \<Birds,Photo\>

\<Birds,Audio\>

\<Birds,Video\>

For these kind of keywords, a multi-line textbox is displayed.

Hypertext: \<Birds,Photo\>

Hypertext: \<Birds,Audio\>

Hypertext: \<Birds,Video\>

There is one exception to the above mentioned rules. For the following
INI keywords, a list is displayed for the values. The **Browse** button
is not visible.

MapInfo Server --

\- GEOMETRY TYPE

**Back -** Display the previous (First) panel.

**Cancel -** Close the **Define Warehouse Configuration File** utility.

**Finish -** Create the warehouse configuration file.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Warehouse Configuration File                  |
| Utility](121614.htm){target="_self"}                                  |
|                                                                       |
| [Introduction to Define Warehouse Configuration                       |
| File](introduction_define_warehouse_config_files.htm){target="_self"} |
|                                                                       |
| [Workflow for ArcView and MapInfo Data                                |
| Servers](arcinfo.htm){target="_self"}                                 |
|                                                                       |
| [Workflow for CAD Data Servers](cad_data_servers.htm){target="_self"} |
|                                                                       |
| [Workflow for File Geodatabase Data                                   |
| Server](532312.htm){target="_self"}                                   |
|                                                                       |
| [Workflow for G/Technology Data Server](326004.htm){target="_self"}   |
|                                                                       |
| [Workflow for I/CAD Map Data Server](326021.htm){target="_self"}      |
|                                                                       |
| [Workflow for KML Data Server](326024.htm){target="_self"}            |
|                                                                       |
| [Workflow for WCS Data Server](326031.htm){target="_self"}            |
|                                                                       |
| [Workflow for WMS Data Server](326059.htm){target="_self"}            |
|                                                                       |
| [Workflow for WMTS Data Server](710504.htm){target="_self"}           |
|                                                                       |
| [First Panel - Select Data Server                                     |
| Dialog](select_data_server_dialog_box.htm){target="_self"}            |
|                                                                       |
| [Modify Keyword Value                                                 |
| Dialog](modify_keyword_value_dialog_box.htm){target="_self"}          |
|                                                                       |
| [Geometry Type - MapInfo Server Keyword Value                         |
| Dialog](geometry_type_mapinfo_dialog_box.htm){target="_self"}         |
|                                                                       |
| [Font-related keywords                                                |
| Dialog](font-related_keywords_dialog_box.htm){target="_self"}         |
|                                                                       |
| [Technical Support and                                                |
| Information](customer_support_1.htm){target="_self"}                  |
|                                                                       |
| [About Hexagon](573725_9.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_8.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
