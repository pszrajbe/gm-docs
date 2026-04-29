###### Log_Tab {#t342930 .heading6}

This tab lets you specify logging parameters.  A choice of a text log
file, an Access table, or both can be selected to display any errors
that may occur when Schema Remodeler is executed.

### Tab Options {#tab-options .heading3}

**Output to log file**

This check box lets you output logging information to a text file.  This
text file will contain a description of any errors that were produced by
the transformations and their causes.

**Log file name**

Lets you enter the location and name of the log file to be output.  If
the file currently exists, its contents are cleared the next time Schema
Remodeler is executed.  The default log file name is *SRLog.log*.  The
**Browse** button lets you select an existing log file.

**View**

Lets you view the log file if it already exists.  This button is
disabled if the log file does not exist.

**View log file**

This check box lets you indicate if the log file should be displayed
automatically immediately after the execution of Schema Remodeler.  If
checked, the log file is displayed.

**Output failed features to \*\_ERROR table**

If this check box is checked, data that does not correctly process
during the transformations is saved to the \*\_ERROR table in the
transformation warehouse (for example, *States_ERROR*).  You can view
these features using GeoMedia Professional.  **NOTE** This option only
applies when the output target is **Output to database**.
