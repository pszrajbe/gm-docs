#### RICH TEXT, SERVE RICH TEXT {#t132471 .heading4}

If you want the text to be served as unformatted text, the INI keyword
**SERVE RICH TEXT** has to be set to FALSE. The default value of this
keyword is TRUE.

To serve rich text, the data server needs rich text parameters (such as
the font scaling factor and the bold, italic, and underline options) in
addition to the font details available in the MAP file. This mapping can
be specified using the FONT keyword.

If the font information is available in the MAP file, the data server
serves rich text with the following parameters:

- Font name taken from the font table in the MAP file
- Font size calculated by multiplying the text height with the font
  scaling factor
- Other font parameters (along with the font size) taken from the font
  mapping specified in the INI file
- Color taken from the text element's color

If the font information is not available in the MAP file, the data
server serves rich text with the default font details specified using
the DEFAULT FONT keyword. Otherwise, text is served as rich text with a
default font of Arial and a default font scaling factor of 0.1.

If the **SERVE RICH TEXT** keyword was set to FALSE, the data server
ignores the other font parameters and serves all the text as unformatted
text.

**Syntax:**

\[RICH TEXT\]

SERVE RICH TEXT = \<TRUE/FALSE\>

FONT \<font name1\> =
\[b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

FONT \<font name2\> =
\[b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

DEFAULT FONT=\<TrueType font name\>
\[,b\]\[,i\]\[,u\]\[,fscale:\<value\>\]\[,pitch:\<0/1/2\>\]\[,family:\<nil/roman/
swiss/modern/script/decor/tech/bidi\>\]\[,charset:\<value\>\]

**Example:**

\[RICH TEXT\]

FONT Arial =b,fscale:0.01

DEFAULT FONT=Courier New, fscale:0.001

In this case, the data server calculates the font size by multiplying
the text height for all the text elements in Arial font with a value of
0.01 and serves such text as bolded. And if the font information is
missing in the MAP file, the data server serves all the text with the
font name set to *Courier New* and applies a font scale factor of 0.001.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [I/CAD MAP Data Server .INI                                           |
| File](the_i_cad_map_data_server_.ini_file.htm){target="_self"}        |
|                                                                       |
| [GEOMETRY TYPE](geometry_type_icadmap.htm){target="_self"}            |
|                                                                       |
| [NUMBER OF LINKAGES](number_of_linkages.htm){target="_self"}          |
+-----------------------------------------------------------------------+
