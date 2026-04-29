#### COORDINATE SYSTEM (ArcView) {#t132343 .heading4}

The ArcView data server will be able to read a .*csf* file output from
the Define Coordinate Systems executable delivered with the product. The
data server looks initially at the *\<ArcView workspace folder
name\>.ini* file to determine the name of the .*csf* file to be used for
each ArcView theme.

**Syntax:**

COORDINATE SYSTEM:

\<coverage1\> = \<full path and filename of the *.csf* file\>

\<coverage2\> = \<full path and filename of the *.csf* file\>

(For separate coordinate systems for each coverage.)

OR

COORDINATE SYSTEM:

\<ArcView workspace name\>=\<full path and filename of the *.csf* file\>

(For one coordinate system for all coverages.)

If an *\<ArcView workspace name\>.ini* file is not found, the server
will look for a *\<coverage\>.csf* file in the workspace folder.

In the case of the workspace folder having multiple coverages and some
of the coverages not having a *.csf* file, the server will populate the
coordinate system information only for those coverages having a *.csf*
file.

If there are no *.csf* or *.ini* files, the server will not populate the
coordinate system information.

**Example:**

COORDINATE SYSTEM:

roads=C:\\madison\\roads\\roads.csf

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} The ArcView shapefile data server
looks initially in the \<Product\> *\\Warehouses* folder for the
*\<ArcView workspace folder name\>.ini* file corresponding to the
ArcView workspace folder specified in the connection. If this file is
not found there, then it looks for the \<*ArcView workspace folder
name\>.ini* file in the workspace folder.

For GeoMedia Viewer, if an *\<ArcView workspace folder name\>.ini* file
is not found, the ArcView data server will serve the data without any
transformation. For the GeoMedia Desktop tiers, the server will look for
a *\<theme name\>.csf* file in the workspace folder.

For the GeoMedia Desktop tiers only:

- For a workspace folder having multiple themes and some of the themes
  not having a *.csf* file, the server will populate coordinate-system
  information only for the themes having a .*csf* file.
- If there are no *.csf* and *.ini* files, the server will not populate
  the coordinate-system information in the *GCoordinateSystem* table.

+-----------------------------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                                                |
|                                                                                         |
| [ArcView Data Server .INI File](the_arcview_data_server_ini_file.htm){target="_self"}   |
|                                                                                         |
| [MEASURE COLUMN ALIAS:, MINIMUM MEASURE COLUMN ALIAS:, AND MAXIMUM MEASURE COLUMN       |
| ALIAS](measure_column_alias_minimum_maximum_alias.htm){target="_self"}                  |
|                                                                                         |
| [SERVE NUMERIC WIDTH AS INTEGER:, SERVE NUMERIC WIDTH AS LONG:, and SERVE NUMERIC WIDTH |
| AS                                                                                      |
| SINGLE](serve_numeric_width_as_integer_serve_numeric_width_as_long.htm){target="_self"} |
|                                                                                         |
| [TEXT ENCODING](text_encoding.htm){target="_self"}                                      |
+-----------------------------------------------------------------------------------------+
