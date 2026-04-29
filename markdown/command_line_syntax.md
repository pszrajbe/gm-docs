### Command Line Syntax {#t121574 .heading3}

The DefSymFile application supports the following command line syntax:

DefSymFile  \[FileName\]

FileName specifies the complete path to the *.fsm* file that is to be
opened by the utility. Utility opens the file, reads the symbols, and
shows them to the user on the utility's main dialog. If the file does
not exist, then an error is thrown to the user, and the utility's main
dialog is shown.

The command line interface allows the conversion of *.fsm, .dwg, .cel,*
or *.sym* files to SVG format, as shown below:

DefSymFile \[\<FileName\> \| /input \<InputFileName\> /output
\<OutputFileName\>\] \[/h\]

The square brackets identify optional arguments. The pipe character
indicates an OR. The meaning of each argument is described below:

/input flag specifies that the argument following it, InputFileName, is
the source from which symbols are to be exported. InputFileName
specifies the complete path to an *.fsm, .dwg, .cel,* or *.sym* file.

/output flag specifies that the symbols from the InputFileName are to be
exported. The argument following this, OutputFileName, is the
destination to which all the symbols would be exported. OutputFileName
specifies the complete path of the output file that would be created by
the application containing all the symbols in SVG format.  If the file
already exists, then it will be overwritten. If /h or /? flag is
specified then a message window is shown that displays the usage of
DefSymFile command line syntax. The message that will be shown will be:

DefSymFile \[\<FileName\> \| /input \<InputFileName\> /output
\<OutputFileName\>\]

There are three possibilities:

- No command line arguments are provided. In this case, the utility
  displays the GUI without an FSM preloaded.
- Only the path to a *FSM* file is provided (argument to the left of the
  pipe character). In this case, the utility displays the GUI with
  designated FSM preloaded.
- /input and /output flags are specified along with their accompanying
  arguments (everything to the right of the pipe character). This is the
  silent mode, where no GUI is shown and all symbols from the
  InputFileName are exported to OutputFileName in SVG format. The
  utility's exit code indicates success or failure of the command line
  invocation of the utility. The utility returns zero if operation is
  successful; otherwise returns non-zero values. The return values of
  the utility in the silent mode are given below:

**Return Code Description Remarks**

  ------------- --------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Return Code   Description                             Remarks
  0             The operation completed successfully.   This is the return code when the utility executes successfully.
  1             Couldn\'t open the input file.          This is the return code when the utility fails in opening the file specified by the /input flag.  Possible reasons could be either the file does not exist, or it corrupt or is not in a valid format.
  2             Couldn\'t create the output file.       This is the return code when the utility is unable to create the file specified by the /output flag.
  3             Invalid command line syntax.            This is the return code when the user enters invalid command line syntax.
  ------------- --------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

**Some examples on the usage of the command line interface:**

DefSymFile

DefSymFile x:\\symbols\\basemap.fsm

DefSymFile /input x:\\symbols\\basemap.fsm /output
x:\\symbols\\basemap.svg

DefSymFile /input x:\\symbols\\allblocks.dwg /output
x:\\symbols\\allblocks.svg

DefSymFile /input x:\\symbols\\weights.cel /output
x:\\symbols\\weights.svg

DefSymFile /input x:\\symbols\\routeshield.sym /output
x:\\symbols\\routeshield.svgAdd Symbols Dialog Box

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Overview of the Define Symbol File                                   |
| Utility](121565.htm){target="_self"}                                  |
|                                                                       |
| [Defining Symbol Files](defining_symbol_files.htm){target="_self"}    |
|                                                                       |
| [Define Symbol File Dialog                                            |
| Box](define_symbol_file_db.htm){target="_self"}                       |
|                                                                       |
| [Add Symbols Dialog Box](add_symbols_db.htm){target="_self"}          |
|                                                                       |
| [Edit Symbols Dialog Box](edit_symbols_db.htm){target="_self"}        |
|                                                                       |
| [SVG Symbol File                                                      |
| Information](svgsymbolfileinformation.htm){target="_self"}            |
|                                                                       |
| [About Hexagon](573725_7.htm){target="_self"}                         |
|                                                                       |
| [Product Documentation Copyright and Terms of                         |
| Use](759985_6.htm){target="_self"}                                    |
+-----------------------------------------------------------------------+
