##### Output Footprint Feature Attributes {#t367335 .heading5}

### Details {#details .heading3}

The following table shows the data type and size of each output
attribute.

  ---------- ----------------- ------------------
  **Name**   **Type**          **Size (Bytes)**
  ID         AutoNumber        4
  Geometry   PolygonGeometry   120
  FileName   Varchar           variable
  ---------- ----------------- ------------------

**ID**:  The **ID** attribute is an incremental identifier.

**Geometry**:  The **Geometry** attribute contains a Polygon Feature.
 This attribute is not visible from the GeoMedia data window.

**FileName** (optional):  The **FileName** attribute will contain source
information.  The size of the FileName attribute is determined by the
maximum length of all the input file names.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} This output feature can be used as
input into the **[Elevation
Workbench](lidarworkbench-details.htm "Elevation Workbench"){#h368054
.jumptemplate target="_self"}** command.
