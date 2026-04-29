#### SERVE RICH TEXT: TRUE/FALSE (And the Related INI Keywords) {#t132361 .heading4}

The following INI variables help the user in specifying the font details
to serve the text in rich text format:

SERVE RICH TEXT: TRUE/FALSE:  You can specify that all the text be
served as rich text with this INI variable. The default value of this
variable, in the absence of the text font related INI variables (SERVE
RICH TEXT and FONT NUMBER), is FALSE. The client will ignore the
LegendEntry extension served by the data server for the text features
populated in rich text format if SERVE RICH TEXT: is set to TRUE.

FONT NUMBER:  This INI variable is used to map the MicroStation font
number to the font name of rich text format, along with the font pitch,
font family, character set, bold, underline, italic qualifiers and the
scaling factor for the corresponding font. This helps in serving the
text in user specified font. An IGDS text element has the font
information as the font number, which is again mapped to the font name,
using an external font resource file. The user can specify the font
scaling factor (with the fscale: identifier) to be used to map the text
height to the font size, while serving the text in rtf. This value will
be multiplied with the text height (in decimal master design file units)
and rounded off to the nearest integer to get the font size of the *rtf*
text. The default value of the font scaling factor, is 0.1.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This 0.1 value, in terms of
decimal master design file units, is required on a per-font basis
because the character size differs from font to font.  A default value
of 0.1 is chosen following the precedent of the ExportToDesignFile
service.

The value specified against the charset: identifier specifies the
character set of a font in the font table. The default value of this
identifier is 0. The value specified against the pitch: identifier
specifies the pitch of the font in the font table. The valid values for
the pitch identifier are 0 (default pitch), 1 (fixed pitch) and 2
(variable pitch). The default value of this identifier is 0. The value
specified against the family: identifier specifies the family of the
font in the font table. The valid values are nil, roman, swiss, modern,
script, decor, tech, bidi. The default value of this identifier is
*nil*.

You must mention the mapping for all the font numbers used in the design
file. The syntax is as follows:

FONT NUMBER \<font number1\> =
\<fontname1\>\[,b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

FONT NUMBER \<font number2\>= \<font
name2\>\[,b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

DEFAULT FONT = \<font
name3\>\[,b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

The keyword DEFAULT FONT allows all the text elements (other than those
mapped explicitly in the INI file) to be displayed in the font as
specified against the keyword DEFAULT FONT.

**Example:**

FONT NUMBER 1 = Arial,ul,fscale:7

FONT NUMBER 2 = Times New Roman,b,i,ul,fscale:10

FONT NUMBER 3 = Times New Roman

DEFAULT FONT = Courier New,b,fscale:8

In the above example, the MicroStation font number 1 will be mapped to
Arial font and text will be underlined and the font size of the text
will be 7 times the text height in decimal master design file units.
 This means that if the MicroStation text element had a text height of 2
decimal master design file units, the *rtf* text will be served with a
font size of 14.  In the above example, MicroStation font number 3 will
be mapped to the Times New Roman font with a font scaling of 10, which
is the default font scale factor.

The font names specified in the INI file will not be validated. If the
client does not recognize the font name for a particular text element,
then the display font for that text element will be according to the
client's behavior.

In the absence of the font mapping keyword in the INI file, or in the
absence of a mapping for a particular font number and the DEFAULT FONT,
the default font of Arial will be used.

The font mapping specified in the INI file is ignored if the INI
variable SERVE RICH TEXT: is set to FALSE.

+-----------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                          |
|                                                                                   |
| [CAD Data Server .INI File](the_cad_data_server_ini_file.htm){target="_self"}     |
|                                                                                   |
| [General Keywords](general_keywords.htm){target="_self"}                          |
|                                                                                   |
| [CACHE FILE](cache_file.htm){target="_self"}                                      |
|                                                                                   |
| [CACHE UPTODATE](cache_uptodate.htm){target="_self"}                              |
|                                                                                   |
| [LOCK TIMEOUT THRESHOLD](lock_timeout_threshold.htm){target="_self"}              |
|                                                                                   |
| [IGDS Keywords](igds_keywords.htm){target="_self"}                                |
|                                                                                   |
| [GRAPHICSTEXTSTRING DELIMITER](graphicstextstring_delimiter.htm){target="_self"}  |
|                                                                                   |
| [FORCE TEXT JUSTIFICATION (CAD)](force_text_justification.htm){target="_self"}    |
|                                                                                   |
| [SERVE CELL ORIGIN, SERVER CELL GEOMETRY, and SERVE CELL TEXT                     |
| Keywords](serve_cell_keywords.htm){target="_self"}                                |
|                                                                                   |
| [SERVE CELL ORIGIN](serve_cell_origin.htm){target="_self"}                        |
|                                                                                   |
| [SERVE CELL GEOMETRY](serve_cell_geometry.htm){target="_self"}                    |
|                                                                                   |
| [SERVE CELL TEXT](serve_cell_text.htm){target="_self"}                            |
|                                                                                   |
| [TEXT ORIGIN BY RANGE](text_origin_by_range.htm){target="_self"}                  |
|                                                                                   |
| [GROUP TEXT BY GRAPHIC GROUP:                                                     |
| TRUE/FALSE](group_text_by_graphic_group___true_false.htm){target="_self"}         |
|                                                                                   |
| [GROUP GEOMETRY BY GRAPHIC GROUP:                                                 |
| TRUE/FALSE:](group_geometry_by_graphic_group___true_false_.htm){target="_self"}   |
|                                                                                   |
| [AutoCAD Keywords](autocad_keywords.htm){target="_self"}                          |
|                                                                                   |
| [SERVE BLOCK ORIGIN](serve_block_origin.htm){target="_self"}                      |
|                                                                                   |
| [SERVE BLOCK GEOMETRY](serve_block_geometry.htm){target="_self"}                  |
|                                                                                   |
| [SERVE BLOCK TEXT](serve_block_text.htm){target="_self"}                          |
|                                                                                   |
| [SERVE RICH TEXT: TRUE/FALSE:](serve_rich_text___true_false_.htm){target="_self"} |
|                                                                                   |
| [MicroStation V8 Keywords](microstation_v8_keywords.htm){target="_self"}          |
|                                                                                   |
| [GRAPHICSTEXTSTRING DELIMITER: (MicroStation                                      |
| V8)](graphicstextstring_delimiter__(microstation_v8).htm){target="_self"}         |
|                                                                                   |
| [SERVE RICH TEXT: TRUE/FALSE (MicroStation V8):](287322.htm){target="_self"}      |
|                                                                                   |
| [GROUP TEXT BY GRAPHIC GROUP:                                                     |
| TRUE/FALSE](group_text_by_graphic_group___true_false_1.htm){target="_self"}       |
|                                                                                   |
| [GROUP GEOMETRY BY GRAPHIC GROUP:                                                 |
| TRUE/FALSE:](group_geometry_by_graphic_group___true_false__1.htm){target="_self"} |
|                                                                                   |
| [FORCE TEXT JUSTIFICATION : LOWERLEFT / CENTERLEFT /                              |
| UPPERLEFT:](264896.htm){target="_self"}                                           |
|                                                                                   |
| [SERVE TEXTNODE AS MULTILINE TEXT](264898.htm){target="_self"}                    |
|                                                                                   |
| [MAXIMUM NUMBER OF FILES OPEN](265569.htm){target="_self"}                        |
+-----------------------------------------------------------------------------------+
