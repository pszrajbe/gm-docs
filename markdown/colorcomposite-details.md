#### Color Composite {#t367359 .heading4}

On the **Grid** tab, in the **Analysis** panel, click **Visualization \>
Color Composite.**

The **Color Composite** command creates color composite images from
multi-channel electromagnetic energy intensity (e.g., light) data sets.
It is commonly used with multi-channel remote sensing imagery such as
that produced by the
[Landsat](glossary.htm#o368997 "Landsat Mission"){#h370585 .jumptemplate
target="_self"} Thematic Mapper and
[SPOT](glossary.htm#o369006 "SPOT"){#h372097 .jumptemplate
target="_self"} (Système Pour l\'Observation de la Terre) satellites.
Effective use of this command requires a good working knowledge of
remote sensing imagery and an understanding of color theory.

### Inputs {#inputs .heading3}

**Color Composite** supports up to three **Source layers** of light
intensity information: a **Red** layer, a **Green** layer, and a
**Blue** layer. **Source layer** can be 8-bit data type with values
ranging from \"0\" (no light) to \"255\" (full intensity). Source layers
that are 16-bit data type with values ranging frmo 0 to 65535 are not
supported. Drop-down lists are used to specify the grid layers used as
input. As each layer is specified, a thumbnail image of the layer is
displayed in the preview area below the layer name, as well as a preview
of the **Result layer**, showing the contribution of the input layers
and parameters specified to that point.

Each of the input layer thumbnails can be panned; the panning is echoed
by the other input layer thumbnail images and the **Result layer**
preview image.

### Results {#results .heading3}

The **Result layer** is a false color composite image that can be used
for visualization, visual feature identification, or combined with other
results to provide context.

As input layers are specified, and values entered for **Offset** and
**Weight**, a thumbnail image of the Result layer is displayed. This
preview is useful for experimenting with different combinations of input
layers and parameters.

### Details {#details .heading3}

A **Weight** **and Offset** value can be specified for each **Source
layer**. The default Weight value is 100, and the default Offset value
is 0. Different values can be input by typing numerical values in the
appropriate field, or by moving the sliders.

The **Weight** value controls contrast by stretching or compressing the
value range. When a weighting factor is used to compress the data range,
the contrast is reduced in the **Result layer**; when a weighting factor
is used to stretch the data range, the contrast in the **Result layer**
is increased. Valid inputs for this option are 0% to 25,600%.

The **Offset** value controls brightness by shifting the intensity
value. When a positive value is specified, the shift is additive and
brightness is increased. When a negative value is specified, the shift
is subtractive and brightness is decreased. Valid inputs for this option
are -255 to 255.

The **Weight** and **Offset** options are best used in tandem. These
options are applied as follows to determine the contribution of each
channel to the final composite image:

Channel contribution = (input value + offset) \* (weight/100)

In the following illustration, the **Offset** and **Weight** options are
set to produce a maximized contrast stretch for a single **Source
layer**:

![](o368184.png){#f368184 .hgdalloutputslinkedgeomediatemplate
height="422" width="358" vspace="0" hspace="0" align="bottom"
border="0"}

In the example above, the **Source layer** contains a data range of 50
to 200. To maximize the **Source layer** contrast, an **Offset** of -50
is specified to shift the data range to start at 0, then a **Weight** of
170 percent is specified to stretch the data range to the maximum value
(255).

The **Weight** value (170) is derived using the desired maximum contrast
value (255) divided by the actual **Source layer** data range or
(200-50=150) x 100.

These settings will create a **Result layer** of maximum contrast. This
method of determining the optimal settings for a **Source layer** can be
applied to all **Source layers**, thereby creating a color composite
with a high level of contrast.

The **Precision** parameter specifies the level of precision or channel
depth, expressed as bits per channel (i.e., bits per input layer), of
the **Result layer**. The larger this parameter is, the higher the color
precision of the **Result layer**, the greater the number of output
zones, and the longer it will take the operation to execute. For a
**Precision** value of n, each input layer can contribute up to 2^n^
levels of intensity information, and there can be, with three channels
(input Layers), up to 2^n^ x 2^n^ x 2^n^ zones in the **Result laye**r.
At, for example, a **Precision** value of 4 bits per input layer, each
channel can contribute 16 levels of intensity information to the
**Result layer**, with a potential for 4,096 output zones.

**Reset** returns all **Weight** and **Offset** settings to their
default values.

[Color Composite
Example](colorcomposite-example.htm "Color Composite Example"){#h368186
.jumptemplate target="_self"}

[Color Composite
Troubleshooting](colorcomposite-errors.htm "Color Composite Troubleshooting"){#h368187
.jumptemplate target="_self"}
