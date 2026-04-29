### Font-related keywords Dialog {#t121655 .heading3}

Define FONT-related keywords of AutoCAD, IGDS, and MicroStation V8
scanners. To open this dialog, select a data server; select a DEFAULT
FONT, FONT NAME, or FONT NUMBER keyword from the **Available** keywords
box in the second panel (Set values for INI keywords) of the wizard; and
click **Add**. The appearance varies depending upon the data server
selected.

![](o121656.png){#f121656 .hgdalloutputslinkedgeomediatemplate
height="412" width="564" vspace="0" hspace="0" align="bottom"
border="0"}

### Dialog Options {#dialog-options .heading3}

**Keyword name -** Displays the keyword name whose value is being set or
modified. This text box is always disabled.

**Font number box -** Shown only in the case of a MicroStation V7 or
MicroStation V8 FONT NUMBER keyword. It is populated with the font
numbers already mapped (if any) and allows you to map the MicroStation
V7 or MicroStation V8 font number to the Microsoft font settings. You
can type in a new font number for mapping. Selecting any font number
from the box populates all other controls in the **Target font details**
frame with the corresponding settings.

**Font name box** - Shown only in the case of a AutoCAD - FONT NAME
keyword. It is populated with the font names already mapped (if any).
You can map the AutoCAD SHX font name to the Microsoft font settings.
You can type in a new font name for mapping. Selecting any font name in
the box populates all other controls in the **Target font details**
frame with the existing corresponding settings.

**Target Font Details** - Select the font, font style, and additional
parameters, such as Pitch, Character set, and Scaling factor.

**Font style -** Contains check boxes for Bold, Italic, and Underline.
For the AutoCAD scanner, the Underline qualifier is not applicable and
is always disabled. For the MicroStation V8 scanner, the Italic and
Underline qualifiers are not applicable and are always disabled.
Checking any box includes the corresponding qualifier in the keyword
value. For a new mapping, if the default font mapping already exists,
the check boxes reflect the default settings. If the default font
mapping does not exist, the check boxes are unchecked.

**Font -** Lists all the fonts installed on the system (editable). If
the default font setting is already defined, the default font is
selected by default in the box. Otherwise, no font is selected in the
box.

**Font family -** Lists the font family names --- nil, roman, swiss,
modern, script, decor, tech, and bidi. If the default font setting is
already defined, the default font family is selected by default in the
box.

**Pitch -** Lists the font pitch settings --- 0 (Default pitch), 1
(Fixed pitch), and 2 (Variable pitch). If the default font setting is
already defined, the default pitch is selected by default in the box.

**Character set -** Specify the character set. Only positive numeric
values are valid. If the default font setting is already defined, the
text box is populated with the default font character set.

**Scaling factor -** Specify the scaling factor. Only positive numeric
values are valid. If the default scaling factor is already defined, the
text box is populated with the default scaling factor. Otherwise, it is
populated with the default scaling factor of the scanner.

**Description** - Descriptive help for the keyword.

**OK -** Update the value list box on the second panel (Set values for
INI keywords) of the wizard with all the modifications and to close the
dialog. Enabled only when a font name is specified on the dialog.

**Cancel** - Close this dialog without saving modifications.

**Apply -** Update the value list box on the second panel (Set values
for INI keywords) with all the modifications done for the selected font
number/font name. Clicking Apply does not close the dialog.

Visible for the FONT NUMBER/FONT NAME keywords.

Not visible for the DEFAULT FONT keyword

**Close -** Close the dialog without saving any updates or changes to
font mapping since the last **Apply**.

Visible for the FONT NUMBER/FONT NAME keywords.

Not visible for the DEFAULT FONT keyword.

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
| [Second Panel - Set Values for INI                                    |
| Keywords](set_values_for_ini_keywords_dialog_box.htm){target="_self"} |
|                                                                       |
| [Modify Keyword Value                                                 |
| Dialog](modify_keyword_value_dialog_box.htm){target="_self"}          |
|                                                                       |
| [Geometry Type - MapInfo Server Keyword Value                         |
| Dialog](geometry_type_mapinfo_dialog_box.htm){target="_self"}         |
|                                                                       |
| [Technical Support and                                                |
| Information](customer_support_1.htm){target="_self"}                  |
|                                                                       |
| [About Hexagon](573725_9.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_8.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
