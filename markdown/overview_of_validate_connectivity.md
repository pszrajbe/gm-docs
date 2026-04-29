##### Validate Connectivity {#t341666 .heading5}

Use **Validate Connectivity** to detect connectivity anomalies for all
combinations of the features within multiple feature classes.
 *Connectivity anomalies* are anomalies that exist in the spatial
relationship between features.  Validate Connectivity checks for
connectivity anomalies between each feature that belongs to one of the
specified feature classes.

The results of the anomaly detection are output as a
[![](arrowright.gif){#i386656 .expandicon border="0"}static
queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
.expandingblocktemplate target="_self"}. The anomaly geometry is
displayed in the Queued Edit Map Window.

::: {#d386656 .expandingblock style="display:none"}
All Static Queue table reference/metadata is stored in the **GQueue**
table, as shown in the image below. The Static Queue table name entries
are in the **Queue Name** column. If you remove or delete these static
queues by manually editing the warehouse, the metadata in the GQueue
table is not deleted. However, if you delete the static queue from the
GeoMedia professional Queued Edit control, the metadata is created
properly.

![QE Issue](o376960.png){#f376960 .hgdalloutputslinkedgeomediatemplate
height="167" width="473" vspace="0" hspace="0" align="bottom"
border="0"}
:::

To resolve anomalies, you can add the feature classes of interest to the
Queued Edit Map Window legend and then resolve the anomaly in the
original features.  Or you can resolve the anomalies in any map window.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For information about how
coordinates systems are handled in Validate Connectivity, see
[Coordinate System Handling with the Data Integration and Validation
Tools](how_coordinate_systems_are_handled_in_geomedia_fusion.htm "Coordinate System Handling with the Data Integration and Validation Tools"){#h648014
.jumptemplate target="_self"}.

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
 It is strongly recommended that you use [Validate
Geometry](overview_of_validate_geometry.htm "Validate Geometry"){#h349307
.jumptemplate target="_self"} to correct any geometric problems that may
exist in your data (for example, zero-area areas and zero-length lines)
before using Validate Connectivity.
