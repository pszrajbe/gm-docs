##### Output Point Feature Attributes {#t367334 .heading5}

LAS files contain LiDAR point records. Each record contains information
including an **Intensity** attribute and a **Classification** attribute.

### Details {#details .heading3}

The following table shows the data type and size of each output
attribute.

  -------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------- ------------------
  **Name**                                                                                                                                                             **Type**        **Size (Bytes)**
  [ID](output_point_feature_attributes.htm#o371754 "Output Point Feature Attributes - ID"){#h371772 .jumptemplate target="_self"}                                      AutoNumber      4
  [Geometry](output_point_feature_attributes.htm#o371755 "Output Point Feature Attributes - Geometry"){#h371773 .jumptemplate target="_self"}                          PointGeometry   40
  [Return](output_point_feature_attributes.htm#o371756 "Output Point Feature Attributes - Return"){#h371774 .jumptemplate target="_self"}                              Byte            1
  [Classification](output_point_feature_attributes.htm#o371757 "Output Point Features - Classification"){#h371775 .jumptemplate target="_self"}                        Byte            1
  [ClassificationFlag](output_point_feature_attributes.htm#o371758 "Output Point Feature Attributes - ClassificationFlag"){#h371776 .jumptemplate target="_self"}      Byte            1
  [Intensity](output_point_feature_attributes.htm#o371759 "Output Point Feature Attributes - Intensity"){#h371777 .jumptemplate target="_self"}                        Integer         2
  [Elevation](output_point_feature_attributes.htm#o371760 "Output Point Feature Attributes - Elevation"){#h371778 .jumptemplate target="_self"}                        Double          8
  [RGBColor](output_point_feature_attributes.htm#o371761 "Output Point Feature Attributes - RGBColor"){#h371779 .jumptemplate target="_self"} (Input Data Dependent)   Long Integer    4
  [FileName](output_point_feature_attributes.htm#o371762 "Output Point Feature - FileName"){#h371780 .jumptemplate target="_self"} (Optional)                          Varchar         variable
  -------------------------------------------------------------------------------------------------------------------------------------------------------------------- --------------- ------------------

[]{#o371754}

###### Output Point Feature Attributes - ID {#t371754 .heading6}

**ID**:  The **ID** attribute is an incremental identifier.

[]{#o371755}

###### Output Point Feature Attributes - Geometry {#t371755 .heading6}

**Geometry**:  The **Geometry** attribute contains a Point Feature.
 This attribute is not visible from the GeoMedia data window.

[]{#o371756}

###### Output Point Feature Attributes - Return {#t371756 .heading6}

**Return:**  The **Return** number is the pulse return number for a
given output pulse.  A given output laser pulse can have many returns,
and they must be marked in sequence of return.  The first return will
have a return number of one, the second a return number of two, and so
on up to five returns.

[]{#o371757}

###### Output Point Features - Classification {#t371757 .heading6}

**Classification:**  The **Classification** attribute contains a
classification value for each point. The classification value is an
integer that can range from 0 to 31. Classification of LAS files must
adhere to the following LAS 1.1 standard.

+-----------------------------------+------------------------------------------------------------------------------------+
| **Classification Value**          | **Meaning**                                                                        |
+-----------------------------------+------------------------------------------------------------------------------------+
| 0                                 | Created, never classified                                                          |
+-----------------------------------+------------------------------------------------------------------------------------+
| 1                                 | [![](arrowright.gif){#i368069 .expandicon                                          |
|                                   | border="0"}Unclassified](javascript:toggleBlock('368069') "Unclassified"){#h368069 |
|                                   | .expandingblocktemplate target="_self"}                                            |
|                                   |                                                                                    |
|                                   | ::: {#d368069 .expandingblock style="display:none"}                                |
|                                   | 0 and 1 are Unclassified to maintain compatibility with existing classification    |
|                                   | software.  The ASPRS have extended the idea of classification value 1 to include   |
|                                   | cases in which data have been subjected to a classification algorithm but emerged  |
|                                   | in an undefined state. For example, data with class 0 is sent through an algorithm |
|                                   | to detect man-made structures -- points that emerge without having been assigned   |
|                                   | as belonging to structures could be re-mapped from class 0 to class 1.             |
|                                   | :::                                                                                |
+-----------------------------------+------------------------------------------------------------------------------------+
| 2                                 | Ground                                                                             |
+-----------------------------------+------------------------------------------------------------------------------------+
| 3                                 | Low Vegetation                                                                     |
+-----------------------------------+------------------------------------------------------------------------------------+
| 4                                 | Medium Vegetation                                                                  |
+-----------------------------------+------------------------------------------------------------------------------------+
| 5                                 | High Vegetation                                                                    |
+-----------------------------------+------------------------------------------------------------------------------------+
| 6                                 | Building                                                                           |
+-----------------------------------+------------------------------------------------------------------------------------+
| 7                                 | Low Point (noise)                                                                  |
+-----------------------------------+------------------------------------------------------------------------------------+
| 8                                 | Model Key-point (mass point)                                                       |
+-----------------------------------+------------------------------------------------------------------------------------+
| 9                                 | Water                                                                              |
+-----------------------------------+------------------------------------------------------------------------------------+
| 10                                | Reserved for ASPRS Definition                                                      |
+-----------------------------------+------------------------------------------------------------------------------------+
| 11                                | Reserved for ASPRS Definition                                                      |
+-----------------------------------+------------------------------------------------------------------------------------+
| 12                                | [![](arrowright.gif){#i368070 .expandicon border="0"}Overlap                       |
|                                   | Points](javascript:toggleBlock('368070') "Overlap Points"){#h368070                |
|                                   | .expandingblocktemplate target="_self"}                                            |
|                                   |                                                                                    |
|                                   | ::: {#d368070 .expandingblock style="display:none"}                                |
|                                   | Overlap Points are points that were immediately culled during the merging of       |
|                                   | overlapping flight lines.                                                          |
|                                   | :::                                                                                |
+-----------------------------------+------------------------------------------------------------------------------------+
| 13 - 31                           | Reserved for ASPRS Definition                                                      |
+-----------------------------------+------------------------------------------------------------------------------------+

[]{#o371758}

###### Output Point Feature Attributes - ClassificationFlag {#t371758 .heading6}

**ClassificationFlag:**  The **ClassificationFlag** attribute contains
information regarding how the point was generated.  The possible values
are:

  ----------- ------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------
  **Value**   **Meaning**                          **Description**
  0           No information                       No information was recorded.
  1           Synthetic                            If set then this point was created by a technique other than LiDAR collection, such as digitized from a photogrammetric stereo model.
  2           Key-point                            If set, this point is considered to be a model key-point and this generally should not be withheld in a thinning algorithm.
  3           Synthetic and Key-point              See descriptions for values 1 and 2.
  4           Withheld                             If set, this point should not be included in processing (synonymous with Deleted).
  5           Synthetic and Withheld               See descriptions for values 1 and 4.
  6           Key-point and Withheld               See descriptions for values 2 and 4.
  7           Synthetic, Key-point, and Withheld   See descriptions for values 1, 2, and 4.
  ----------- ------------------------------------ ---------------------------------------------------------------------------------------------------------------------------------------

These flags are used individually or collectively (i.e. added together)
to create a possible value range of 0 through 7 (i.e. the valid values
for a **ClassificationFlag** are 0, 1, 2, 4 and 3, 5, 6, 7). For
example, if the **ClassificationFlag** field contained a value of 3, the
point in question would be a Key-point that was created synthetically.

[]{#o371759}

###### Output Point Feature Attributes - Intensity {#t371759 .heading6}

**Intensity:**  The **Intensity** attribute contains the intensity value
for each point. The intensity value is used to represent the pulse
return magnitude.

Specifically, in addition to collecting x, y, and z information, LiDAR
systems have the capability to capture the pulse return magnitude (LiDAR
Intensity). LiDAR intensity values are typically expressed as
percentages and these percentage values differ depending on the type of
surface being evaluated (i.e. snow can reflect 90% while black asphalt
may only reflect 5% of the beam of light).

Intensity is defined as the ratio of strength of reflected light to that
of emitted light, and is influenced mainly by the reflectance of the
reflecting object. Reflectance varies with material characteristics as
well as the light used, and different materials have different
reflectance values. Studies have shown that intensity values have some
commonalities. For example, after researchers examined a number of LiDAR
files, the following general observations were made:

1.  Asphalt reflectance values fall in the 10%\~20% range.
2.  Grass reflectance values fall in the 50% range.
3.  Trees reflectance values fall in the 30%\~60% range.
4.  House roofs reflectance values fall in the 20% range.

Thus, each class has a different intensity and a rough classification
can be established (i.e. users can make use of intensity values in an
elevation data set to produce an orthometric georeferenced image that
loosely represents a land use map).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} These image maps are useful to
help provide land use context, but these images are typically used by an
analyst as ancillary data for post-processing.

![](o368059.png){#f368059 .hgdalloutputslinkedgeomediatemplate
height="312" width="440" vspace="0" hspace="0" align="bottom"
border="0"}

[LiDAR Intensity Example]{.small}

(Image Source: Spencer B. Gross, Inc. Mapping & Aerial Photography)

[]{#o371760}

###### Output Point Feature Attributes - Elevation {#t371760 .heading6}

**Elevation:**  The **Elevation** attribute contains the Z value for the
point.  This information is provided in the Geometry attribute; however,
providing and Elevation attribute allows for easy access.

[]{#o371761}

###### Output Point Feature Attributes - RGBColor {#t371761 .heading6}

**RGBColor** - Input Data Dependent:  The **RGBColor** attribute
contains the red, green, and blue color channels as a long integer. This
value is used to represent a color for each point. LAS files do not
always contain this information; therefore, the **RGBColor** column is
created and populated only when one or more of the input LAS files have
a Point Data Record Format (specified in the LAS file header) equal to
two or three.  Specifically,

- If all of the input LAS files have a Point Data Record Format equal to
  two or three, then the **RGBColor** column is created and populated
  with appropriate color information.
- If only one of the input LAS files have a Point Data Record Format
  equal to two or three, then the **RGBColor** column is still created
  but only sparsely populated with the appropriate color information
  (only those records having this information are populated, all other
  records will be NULL).
- If none of the input LAS files have a Point Data Record Format equal
  to two or three, then the **RGBColor** column is not created.

[]{#o371762}

###### Output Point Feature - FileName {#t371762 .heading6}

**FileName** (optional):  The **FileName** attribute will contain source
information.  The size of the **FileName** attribute is determined by
the maximum length of all the input file names.
