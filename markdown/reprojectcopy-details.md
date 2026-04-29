#### Reproject/Copy to a Study Area {#t367260 .heading4}

On the **Grid** tab, in the **Study Area** panel, click **Reproject**.

The **Reproject** command copies the selected grid layer(s) to another
[Study Area](glossary.htm#o369008 "Study Area"){#h370776 .jumptemplate
target="_self"}. When necessary, the layer(s) are reprojected to conform
to the coordinate system and cell resolution of the destination Study
Area.

### Details {#details .heading3}

**Source**

**Study Area**:  Displays the current Study Area.

**Grid layers:**  A list of all the grid layers in the current Study
Area. Select the layers to be reprojected and/or copied, using click,
shift-click or CTRL-click.

**Interpolation method**

Choose the interpolation method best suited to the data type of the grid
layer(s). Use **Lossy near neighbor** for parcel and other filled
polygon data. Use **Near neighbor** for linear features such as stream
or road networks. Use **Bilinear** for most continuous data, and use
**Bicubic** for continuous data when the results of **Bilinear** are not
satisfactory.

The **Interpolation method** works with the **Preserve** option to allow
you to control both the interpolation method and the color/data output.
 The **Interpolation method** determines where to put the cells, and the
**Preserve** option determines what values and colors are assigned to
each cell.  Since these two options work together, the following
interactions have been implemented to assist in determining which
combinations should be used to obtain the desired results.

- The **Lossy Nearest Neighbor** interpolation algorithm does not
  introduce any new data values during the transformation process and
  the system can easily match both the cell value (data) and cell color;
  thus, the **Preserve** drop-down list disables when this interpolation
  method is selected.
- The **Nearest Neighbor** interpolation algorithm does not introduce
  any new data values during the transformation process and the system
  can easily match both the cell value (data) and cell color; thus, the
  **Preserve** drop-down list disables when this interpolation method is
  selected.
- The **Bilinear** interpolation algorithm does introduce new data
  values during the transformation process, and therefore the system
  cannot easily match both the cell value (data) and cell color; thus,
  the **Preserve** drop-down list enables when this interpolation method
  is selected.
- The **Bicubic** interpolation algorithm does introduce new data values
  during the transformation process, and therefore the system cannot
  easily match both the cell value (data) and cell color; thus, the
  **Preserve** drop-down list enables when this interpolation method is
  selected.

**Preserve**

Unlike an image processing system, Grid Analysis layers can contain
color information (to represent images) and/or cell values (to represent
quantifiable data such as elevation, slope, or gradients).  With this
paradigm, users need to be able to bias either the preservation of the
imagery information (color), cell value (data), or ideally, both.  To
accomplish this, the **Reproject** command contains the following data
and color preservation types that allow you to effectively
reproject/copy every type of Grid Analysis layer.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} When upscaling (that is,
projecting larger cells (for example, 30 M) to smaller cells (for
example, 5 M) data during a reprojection process, it is important to
choose the correct combination of settings.  See the recommendations
noted below for each option.  See also [Recommended
Settings](recommended_settings.htm "Recommended Settings"){#h367853
.jumptemplate target="_self"} for further illustration.

+---------------------------+---------------------------+---------------------------+
|                           |                           |                           |
+---------------------------+---------------------------+---------------------------+
| Preservation Option       | Description                                           |
+---------------------------+-------------------------------------------------------+
| Color                     | Preserves cell color but not cell value. When this    |
|                           | option is selected, all cell values in the source     |
|                           | grid layers are discarded and replaced with an RGB    |
|                           | color value; however, cell colors are preserved. The  |
|                           | RGB value is determined by the selected Interpolation |
|                           | method.                                               |
|                           |                                                       |
|                           | ![light_bulb_icon](light_bulb_icon.png){#f769381_1    |
|                           | .sgialloutputslinkedimaginetemplate height="40"       |
|                           | width="40" vspace="0" hspace="0" align="bottom"       |
|                           | border="0"} This option is recommended when using the |
|                           | **Reproject** command to warp grid layers containing  |
|                           | imagery.                                              |
|                           |                                                       |
|                           | ![](o367844.png){#f367844                             |
|                           | .hgdalloutputslinkedgeomediatemplate height="299"     |
|                           | width="681" vspace="0" hspace="0" align="bottom"      |
|                           | border="0"}                                           |
|                           |                                                       |
|                           | ![light_bulb_icon](light_bulb_icon.png){#f769381_2    |
|                           | .sgialloutputslinkedimaginetemplate height="40"       |
|                           | width="40" vspace="0" hspace="0" align="bottom"       |
|                           | border="0"} This option is not recommended when using |
|                           | the **Reproject** command to warp grid layers         |
|                           | containing quantifiable data such as elevation,       |
|                           | slope, or gradients, as original cell values are      |
|                           | lost. Notice in the example provided below that the   |
|                           | color is similar in both samples, but the legend      |
|                           | values are different.                                 |
|                           |                                                       |
|                           | ![](o367845.png){#f367845                             |
|                           | .hgdalloutputslinkedgeomediatemplate height="191"     |
|                           | width="543" vspace="0" hspace="0" align="bottom"      |
|                           | border="0"}                                           |
+---------------------------+---------------------------+---------------------------+
| ![light_bulb_icon](light_bulb_icon.png){#f769381_3    |                           |
| .sgialloutputslinkedimaginetemplate height="40"       |                           |
| width="40" vspace="0" hspace="0" align="bottom"       |                           |
| border="0"} Preserves cell value but not cell color.  |                           |
| When this option is selected, all cell values in the  |                           |
| source grid layers are preserved (as closely as       |                           |
| possible) and the color information is replaced by a  |                           |
| black-through-gray color sequence. The data value is  |                           |
| determined by the selected interpolation method.      |                           |
|                                                       |                           |
| ![light_bulb_icon](light_bulb_icon.png){#f769381_4    |                           |
| .sgialloutputslinkedimaginetemplate height="40"       |                           |
| width="40" vspace="0" hspace="0" align="bottom"       |                           |
| border="0"} This option is recommended when using the |                           |
| **Reproject** command to warp grid layers containing  |                           |
| data.                                                 |                           |
|                                                       |                           |
| ![](o367846.png){#f367846                             |                           |
| .hgdalloutputslinkedgeomediatemplate height="192"     |                           |
| width="544" vspace="0" hspace="0" align="bottom"      |                           |
| border="0"}                                           |                           |
|                                                       |                           |
| The resulting data values will not match the source   |                           |
| layer values perfectly, as values are interpolated    |                           |
| during the transformation process.                    |                           |
|                                                       |                           |
| ![light_bulb_icon](light_bulb_icon.png){#f769381_5    |                           |
| .sgialloutputslinkedimaginetemplate height="40"       |                           |
| width="40" vspace="0" hspace="0" align="bottom"       |                           |
| border="0"} This option is not recommended when using |                           |
| the **Reproject** command to warp grid layers         |                           |
| containing imagery, as the colors are lost.           |                           |
|                                                       |                           |
| ![](o367847.png){#f367847                             |                           |
| .hgdalloutputslinkedgeomediatemplate height="240"     |                           |
| width="543" vspace="0" hspace="0" align="bottom"      |                           |
| border="0"}                                           |                           |
+-------------------------------------------------------+---------------------------+
| Neither color nor data values are discarded; however, |                           |
| data takes precedence over color.  This option is     |                           |
| recommended when using the **Reproject** command to   |                           |
| warp grid layers containing data and color; however,  |                           |
| since data takes precedence over color, some color    |                           |
| anomalies can result when using this option to warp   |                           |
| the grid layer.                                       |                           |
|                                                       |                           |
| For example, if a cell at the top left has a value of |                           |
| 1 and is assigned a color of red, and a cell at the   |                           |
| lower right has a value of 1 and is assigned a color  |                           |
| of green, since the top left cell shares the same     |                           |
| value, it will also be assigned a color of green.     |                           |
|  This potential anomaly is illustrated below using an |                           |
| elevation-based data source.                          |                           |
|                                                       |                           |
| ![](o367849.png){#f367849                             |                           |
| .hgdalloutputslinkedgeomediatemplate height="204"     |                           |
| width="543" vspace="0" hspace="0" align="bottom"      |                           |
| border="0"}                                           |                           |
|                                                       |                           |
| This potential anomaly is also illustrated below      |                           |
| using an image-based data source.                     |                           |
|                                                       |                           |
| ![](o367850.png){#f367850                             |                           |
| .hgdalloutputslinkedgeomediatemplate height="240"     |                           |
| width="541" vspace="0" hspace="0" align="bottom"      |                           |
| border="0"}                                           |                           |
+---------------------------+---------------------------+---------------------------+
| Data, color sequenced     | Data values will be preserved and all colors in the   |
| from source               | result will be sequenced with the original color      |
|                           | sequence assigned to the source layer.  This provides |
|                           | the best possible color interpolation for continuous  |
|                           | data layers.                                          |
|                           |                                                       |
|                           | To illustrate the difference, note the three images   |
|                           | below.  The first image is the source layer before    |
|                           | interpolation.  The second image is the result of a   |
|                           | **Bicubic** interpolation with the original color     |
|                           | sequence assigned.  The third image is the result of  |
|                           | a **Bicubic** interpolation with the **Color**        |
|                           | preservation option selected.  Note the difference    |
|                           | between image two and three.  Image two appears more  |
|                           | "defined."                                            |
|                           |                                                       |
|                           | ![](o367851.png){#f367851                             |
|                           | .hgdalloutputslinkedgeomediatemplate height="177"     |
|                           | width="539" vspace="0" hspace="0" align="bottom"      |
|                           | border="0"}                                           |
|                           |                                                       |
|                           | This option is not recommended when using the         |
|                           | **Reproject** command to warp grid layers containing  |
|                           | imagery, as the colors may not get mapped correctly.  |
|                           |  The resulting color sequence can be distorted, since |
|                           | a color sequence was not applied to the source layer. |
|                           |                                                       |
|                           | ![](o367852.png){#f367852                             |
|                           | .hgdalloutputslinkedgeomediatemplate height="240"     |
|                           | width="535" vspace="0" hspace="0" align="bottom"      |
|                           | border="0"}                                           |
+---------------------------+-------------------------------------------------------+

**Output precision**

Specify a precision for the interpolated output values.  For example,
typing a value of **1.0** rounds interpolated values to the nearest
multiple of 1; typing a value of **0.1** rounds interpolated values to
the nearest tenth.   See the [Output
Precision](outputprecision.htm "Output Precision"){#h367534
.jumptemplate target="_self"} table for more information.  This field is
enabled only if the **Interpolation method** is **Bicubic** or
**Bilinear**, and the **Preserve** field contains a data-related entry
(that is, any selection other than **Color**).

The default value is calculated from the maximum level of decimal
precision defined in the selected rasters legend zone settings.  

![light_bulb_icon](light_bulb_icon.png){#f769381_6
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This field accepts only positive
numerical values.

**Destination**

**Connection:**  Use the drop-down list to choose the destination
connection.

**Study Area:**  When the name of one or more of the layers being copied
already exists in the **Destination Study Area**, a unique grid layer
name is created for each of those layers by appending an underscore and
numeric value to the original name.
