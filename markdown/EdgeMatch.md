### Edge Match Overview {#t341675 .heading3}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This topic applies to the GeoMedia Professional Tier only.

*Edge Matching* is the process of performing integration between
features in data sets that share a common geographic boundary in order
to reconcile disconnects between features, such as overlaps, gaps, and
offsets.  Edge Match provides automatic detection and optional automatic
resolution of features that are candidates for edge matching, according
to rules and parameters you specify.

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} You cannot match an endpoint of a
line with a midpoint of another line. Edge match matches only the
endpoints of lines.

You can use Edge Match on feature data stored in a single data
warehouse, or on feature data stored in two separate warehouses.  

![exclamation_point_icon](769380.png){#f769380_1
.embeddedgiffiletemplate height="32" width="32" vspace="0" hspace="0"
align="bottom" border="0"} The data set(s) must be stored in a
read-write warehouse. **Exception:** When only one of the data sets is
being adjusted, only that data set has to be writable.

![light_bulb_icon](light_bulb_icon.png){#f769381_1
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"} For information about how
coordinates systems are handled in Edge Match, see [Coordinate System
Handling with the Data Integration and Validation
Tools](how_coordinate_systems_are_handled_in_geomedia_fusion.htm "Coordinate System Handling with the Data Integration and Validation Tools"){#h648014
.jumptemplate target="_self"}.

## Workflow and Dataflow {#workflow-and-dataflow .heading2}

The Edge Match workflow and dataflow are shown in the following diagram.
 To see the command to use for each process in the workflow, click on
the process box.

![](o342023.png){#f342023 .hgdalloutputslinkedgeomediatemplate
height="743" width="507" vspace="0" hspace="0" align="bottom"
border="0"}
