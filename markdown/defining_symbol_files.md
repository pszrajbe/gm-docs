### Defining Symbol Files {#t121567 .heading3}

With ****Define Symbol File****, you can create a symbol library that
can be used by the software for point display and in linear and area
patterning. The symbol library is saved as a Scalable Vector Graphics
(\*.*svg*) *file or* as an *\*.fsm* file and can contain symbols from
other *\*.fsm* symbol files, AutoCAD Blocks (*\*.dwg* files), AutoCAD
Drawing Exchange Format files (\*.*dxf* files), MicroStation V7 cells
(*\*.cel* files), Layout Window symbol files (*\*.sym* files), and
MicroStation V8 cell files (\*.*cel* or \*.*dgn*).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}

- You can save output symbol libraries as *.svg* files, but ****Define
  Symbol File**** cannot use *.svg* files as input.
- Symbols that use the same color as the map window background may not
  display exactly as designed. The color may be replaced with another
  color so that the symbols can be seen against the background.
- See the topic ****Creating Symbols**** in the GeoMedia Help for
  information about how to create symbols in the Layout Window.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}

- To have the correct color definition transferred from your
  MicroStation V8 cell library to the new GeoMedia symbol file, copy the
  MicroStation design file's color table used when creating the cells to
  *\<drive\>:\\Program Files (x86)\\Common
  Files\\Intergraph\\GeoMedia\\Program\\Color.tbl*. The RGB definitions
  obtained from the color table will be used when creating the new
  symbols.
- To use the correct *font.rsc* file for your MicroStation V8 cell
  library, may need to edit the MS Resource Files = line in the
  *\<drive\>:\\Program Files
  (x86)\\Hexagon\\\<product\>\\Program\\SymTrans\\MicroStationV8SymRenderer.ini*
  file to set the *font.rsc* file to be the correct one used by your
  cells.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} If you are converting symbols from
a MicroStation V7 or V8 cell library to a *.fsm* file using ****Define
Symbol File**** and you want to preserve the original colors, you need
to use the same color table definitions that you used you created the
MicroStation symbols. The file *. \<drive\>:\\Program Files
(x86)\\Common Files\\Intergraph\\GeoMedia\\Program\\Color.tbl*. is
actually the MicroStation color table used by the product when
converting the cell library to a symbol file. If you used something
other than the standard color table definition in MicroStation when you
created the symbols, replace *Color.tbl* file with your appropriate
MicroStation color table file and the symbols will have the correct
colors.

To Open an Existing Symbol File

1.  Select **GeoMedia Desktop 2023 \> Define Symbol File** from
    **Start** menu.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_2
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} For GeoMedia
    Viewer, select ****GeoMedia Viewer 2023**** \> **Define Symbol
    File** from **Start** menu.

2.  Click ****Open****.

3.  Select an existing symbol file.

The symbols contained in the selected symbol file appear in the [Define
Symbol File Dialog
Box](define_symbol_file_db.htm "Define Symbol File Dialog Box"){#h121568
.jumptemplate target="_self"} dialog box.

``` preformatted-small
```

To Add Symbols to an Existing File

1.  Select **GeoMedia Desktop 2023 \> Define Symbol File** from
    **Start** menu.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_3
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} For GeoMedia
    Viewer, select ****GeoMedia Viewer 2023**** \> **Define Symbol
    File** from **Start** menu.

2.  Open a symbol file.

3.  Click ****Add****.

4.  Select a symbol file, cell file, or block file from the ****Add From
    File**** dialog box.

5.  Click ****Open****.

6.  Select the symbols, cells, or blocks, and insert them into the
    selected file.

7.  Click ****Close**** to close the [Add Symbols Dialog
    Box](add_symbols_db.htm "Add Symbols Dialog Box"){#h121570
    .jumptemplate target="_self"} dialog box.

8.  Click ****Close****.

9.  Save the changes to the symbol file before exiting.

``` preformatted-small
```

To Add Symbols to an Empty File

On the ****Define Symbol File**** dialog box with no symbol file open:

1.  Click ****Add****.
2.  Select a symbol file, cell file, or block file from the ****Add From
    File**** dialog box.
3.  Click ****Open****.
4.  Select the symbols, cells, or blocks, and insert them into the
    selected file.
5.  Click ****Close****.
6.  Click ****Save**** to save the new symbol file.

``` preformatted-small
```

To Create a New Symbol File

Select **GeoMedia Desktop 2023 \> Define Symbol File** from **Start**
menu.

![light_bulb_icon](light_bulb_icon.png){#f769381_4
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For GeoMedia Viewer, select
**GeoMedia Viewer 2023** \> **Define Symbol File** from **Start** menu.

1.  Click ****New****.
2.  Select a symbol file, cell file, or block file from the ****Add From
    File**** dialog box.
3.  Click ****Open****.
4.  Insert new symbols, cells, or blocks into the new symbol file.
5.  Click ****Close**** to close the [Add Symbols Dialog
    Box](add_symbols_db.htm "Add Symbols Dialog Box"){#h121570_2
    .jumptemplate target="_self"} dialog box.
6.  Click ****Close****, ****Save****, or ****Save As****.
7.  Enter a name for the new symbol file on the ****Save As**** dialog
    box, and click ****Save****.

``` preformatted-small
```

To Edit an Existing Symbol

1.  On the ****Define Symbol File**** dialog box with a symbol file
    selected:
2.  Select the symbol to be edited from the ****Library**** list box.
3.  Click ****Edit****.
4.  Change the name or description for the symbol.
5.  Click ****OK****.
6.  Click ****Close****.

``` preformatted-small
```

To Remove a Symbol from a Symbol File

1.  On the ****Define Symbol File**** dialog box with a symbol file
    selected:
2.  Select one or more symbols from the ****Library**** list box.
3.  Click ****Remove****.
4.  Click ****Yes**** on the confirmation dialog box to remove the
    selected symbols from the symbol file.
5.  Click ****Close****.

![light_bulb_icon](light_bulb_icon.png){#f769381_5
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}If all symbols are removed, leaving
an empty file, the file can still be saved as an empty symbol file.

``` preformatted-small
```

To Convert V8 MicroStation cell library cell symbols to GeoMedia .fsm
symbols

The product can use *.fsm* symbols for symbolization in the Map Window.
While GeoMedia delivers some example *.fsm* files
(.\\*\<product\>\\symbols* folder), you may want to convert V8
MicroStation cells to *.fsm* symbols. The ****Define Symbol File****
utility can be used to convert MicroStation cell library (*.cel*) file
cells to new or existing GeoMedia *.fsm* symbols. 

If your MicroStation V8 cells contain text, which is in a font native to
Microstation, the text font is mapped from the RSC file (if available)
or from the MicroStationV8SymRenderer.ini file. Edit
*\<drive\>:\\Program Files
(x86)\\Intergraph\\\<product\>\\Program\\SymTrans\\MicroStationV8SymRenderer.ini*
file and ensure that the MS Resource Files path points to the
MicroStation Font resource (*.rsc*) used for creation of your
MicroStation cells.

MS Resource Files = C:\\Program Files (x86)\\Common
Files\\Intergraph\\*\<product\>*\\Program\\Symtrans\\FONT.RSC

1.  Select **GeoMedia Desktop 2023 \> Define Symbol File** from
    **Start** menu.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_6
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"} For GeoMedia
    Viewer, select ****GeoMedia Viewer 2023**** \> **Define Symbol
    File** from **Start** menu.

    *The* ****Define Symbol File**** *dialog box appears.*

    MicroStation V7 or V8 cells or GeoMedia Layout *.sym* symbols can be
    inserted into an existing or new *.fsm* file. We will create a new
    *.fsm* file.

2.  Select the ****New**** button.

    *The* ****Add From File**** *dialog box appears.*

3.  Change the ****File Type**** to ****.cel****.

4.  Use the ****Add From File**** dialog box to select your *.cel* file
    and select ****Open****.

    *The* ****Add Symbols**** *dialog box appears with the cell names
    listed along the left side.*

5.  Use the \<Shift\> and/or \<Ctrl\> keys and select the cells to
    insert into the *.fsm* file.

6.  Select ****Insert****.

    *The* ****Add Symbols**** *dialog box remains open and can be used
    to Add and Insert more symbols.*

7.  Select ****Close****.

    *The* ****Define Symbol File**** *dialog box is redisplayed.*

8.  Optionally, add more symbols from other *.cel*, *.sym*, or *.dwg*
    files.

9.  Use the ****Save As**** button to save the inserted symbols.

    ![light_bulb_icon](light_bulb_icon.png){#f769381_7
    .sgialloutputslinkedimaginetemplate height="40" width="40"
    vspace="0" hspace="0" align="bottom" border="0"}In a GeoWorkspace
    you can use the ![Application button](o441016.png){#f441016
    .hgdalloutputslinkedgeomediatemplate height="24" width="45"
    vspace="0" hspace="0" align="bottom" border="0"} \> ****Options**** 
    \> ****File Locations**** tab to edit the path to where symbol files
    are located. You may want to consider setting a common shared
    directory on the network and specifying it using UNC paths.

10. Select ****Close****.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Symbol File                                   |
| Utility](121565.htm){target="_self"}                                  |
|                                                                       |
| [Define Symbol File Dialog                                            |
| Box](define_symbol_file_db.htm){target="_self"}                       |
|                                                                       |
| [Add Symbols Dialog Box](add_symbols_db.htm){target="_self"}          |
|                                                                       |
| [Edit Symbols Dialog Box](edit_symbols_db.htm){target="_self"}        |
|                                                                       |
| [Command Line Syntax](command_line_syntax.htm){target="_self"}        |
|                                                                       |
| [SVG Symbol File                                                      |
| Information](svgsymbolfileinformation.htm){target="_self"}            |
|                                                                       |
| [About Hexagon](573725_7.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_6.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
