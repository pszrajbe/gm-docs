##### Tie-point Definitions {#t367256 .heading5}

On the **Grid** tab, in the **Study Area** panel, click **Import**.

When a raster file is imported, the X and Y coordinates need to be
attached to a location within a cell in order to place the file in
geographic space. Specifically, X and Y coordinates can be attached to
one of nine locations (upper left, upper center, upper right, center
left, center, center right, lower left, lower center, and lower right).

![](o367837.png){#f367837 .hgdalloutputslinkedgeomediatemplate
height="280" width="300" vspace="0" hspace="0" align="bottom"
border="0"}

The default location for this parameter is upper left; however, this
default can be overwritten using the tie-point icon
![](o367831.png){#f367831 .hgdalloutputslinkedgeomediatemplate
height="15" width="15" vspace="0" hspace="0" align="bottom" border="0"}.
The tie-point icon is available in all instances where the import file
type does not explicitly encode the location of the tie-point.

The tie-point selection is an important factor to consider when
importing a file. Users need to know how a file was encoded to ensure
proper placement. The example provided below illustrates what happens
when two different tie-point locations are used on the same grid file.

![](o367838.png){#f367838 .hgdalloutputslinkedgeomediatemplate
height="294" width="485" vspace="0" hspace="0" align="bottom"
border="0"}

If the two files were placed into a map window, the location difference
would be apparent. In the example below, this location difference is
illustrated.

![](o367839.png){#f367839 .hgdalloutputslinkedgeomediatemplate
height="241" width="454" vspace="0" hspace="0" align="bottom"
border="0"}

The size of the location shift is dependent on the tie-point options
selected during the import process and the cell resolution. If the cell
resolution in the example above was 100 meters, then the shift would be
equal to 100 meters in the X direction and 100 meters in the Y
direction.
