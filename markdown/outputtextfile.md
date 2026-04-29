#### Output Text File {#t367415 .heading4}

LAS files contain LiDAR point records. Each record contains Meta
information. Meta information includes, among other things, an Intensity
attribute and a Classification attribute. LAZ format is identical to LAS
except for being compressed.

### Details {#details .heading3}

**X Attribute:**  The X attribute contains the X coordinate of the
point.

**Y Attribute:**  The Y attribute contains the Y coordinate of the
point.

**Z Attribute:**  The Z attribute contains the Z value (elevation) for
each point.

**Intensity Attribute:**  The Intensity attribute contains the intensity
value for each point. The intensity value is used to represent the pulse
return magnitude.

Specifically, in addition to collecting x, y, and z information, LiDAR
systems have the capability to capture the pulse return magnitude (LiDAR
Intensity). LiDAR intensity values are typically expressed as
percentages, and these percentage values differ depending on the type of
surface being evaluated (i.e. snow can reflect 90%, while black asphalt
may reflect only 5% of the beam of light).

Intensity is defined as the ratio of strength of reflected light to that
of emitted light, and is influenced mainly by the reflectance of the
reflecting object. Reflectance varies with material characteristics as
well as the light used, and different materials have different
reflectance values. Studies have shown that intensity values have some
commonalities. For example, after researchers examined a number of LiDAR
files, the following general observations were made:

- Asphalt reflectance values fall in the 10%\~20% range.
- Grass reflectance values fall in the 50% range.
- Trees reflectance values fall in the 30%\~60% range.
- House Roofs reflectance values fall in the 20% range.

Thus, each class has a different intensity and a rough classification
can be established (i.e. users can make use of intensity values in a
LiDAR data set to produce an orthometric georeferenced image that
loosely represents a land use map).

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} These image maps are useful to
help provide land use context, but these images are typically used by an
analyst as ancillary data for post-processing.

![](o368059.png){#f368059 .hgdalloutputslinkedgeomediatemplate
height="312" width="440" vspace="0" hspace="0" align="bottom"
border="0"}

**LiDAR Intensity Example**\
(Image Source: Spencer B. Gross, Inc. Mapping & Aerial Photography)

**Classification Attribute:**  The Classification attribute contains a
classification value for each point. The classification value is an
integer that can range from 0 to 31. Classification of LAS files must
adhere to the following LAS 1.1 standard.

  -------------------------- -------------------------------
  **Classification Value**   **Meaning**
  0                          Created, never classified
  1                          Unclassified
  2                          Ground
  3                          Low Vegetation
  4                          Medium Vegetation
  5                          High Vegetation
  6                          Building
  7                          Low Point (noise)
  8                          Model Key-point (mass point)
  9                          Water
  10                         Reserved for ASPRS Definition
  11                         Reserved for ASPRS Definition
  12                         Overlap Points
  13 - 31                    Reserved for ASPRS Definition
  -------------------------- -------------------------------
