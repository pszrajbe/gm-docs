### Coordinate System Handling with the Data Integration and Validation Tools {#t341646 .heading3}

The sections below describe how coordinate system information is handled
by the following components of the Data Integration and Validation
tools:

- Validate Connectivity
- Edge Match
- Conflation

![light_bulb_icon](light_bulb_icon.png){#f769381
.sgialloutputslinkedimaginetemplate height="40" width="40" vspace="0"
hspace="0" align="bottom" border="0"}  It is highly recommended that the
GeoWorkspace coordinate system be set to the warehouse coordinate system
before using Data Integration and Validation tool commands. When
multiple data warehouses are used, it is recommended that the primary
data warehouse be used when possible.

### Validate Connectivity {#validate-connectivity .heading3}

Recordsets that are checked for connectivity anomalies are transformed
to the coordinate system of the GeoWorkspace.  The anomalies identified
are the ones that exist with respect to this coordinate system; in other
coordinate systems, these anomalies may not exist, or others may exist
that are not identified.

The anomaly geometry is then stored in a [![](arrowright.gif){#i386656
.expandicon border="0"}static
queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
.expandingblocktemplate target="_self"}, which transforms the data into
the default coordinate system of the connection where the static queue
is created.   Note that the geometry should always be viewed in the
coordinate system in which the anomalies were detected; that is, in the
GeoWorkspace coordinate system at the time Validate Connectivity was
run.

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

### Edge Match {#edge-match .heading3}

Recordsets that are checked for disconnects are transformed to the
coordinate system of the GeoWorkspace.  However, distance measurements
are made in True (Spheroidal), not Planar, space.  Therefore, two
features that may appear to meet the disconnect criteria using planar
measurements may not be detected as a disconnect, and vice versa.  This
is due to the true spheroidal distance differing from the planar
distance.

The disconnects are then stored in a static queue, which transforms the
data into the default coordinate system of the connection where the
[![](arrowright.gif){#i386656_2 .expandicon border="0"}static
queue](javascript:toggleBlock('386656_2') "Clearing QE tables workflow"){#h386656_2
.expandingblocktemplate target="_self"} is created.  Note that the
geometry should always be viewed in the coordinate system in which the
disconnects were detected; that is, in the GeoWorkspace coordinate
system at the time Edge Match was run.

::: {#d386656_2 .expandingblock style="display:none"}
All Static Queue table reference/metadata is stored in the **GQueue**
table, as shown in the image below. The Static Queue table name entries
are in the **Queue Name** column. If you remove or delete these static
queues by manually editing the warehouse, the metadata in the GQueue
table is not deleted. However, if you delete the static queue from the
GeoMedia professional Queued Edit control, the metadata is created
properly.

![QE Issue](o376960.png){#f376960_1 .hgdalloutputslinkedgeomediatemplate
height="167" width="473" vspace="0" hspace="0" align="bottom"
border="0"}
:::

### Conflation {#conflation .heading3}

Recordsets that are linked are transformed to the coordinate system of
the GeoWorkspace.   The link data is stored in the link tables in this
coordinate system.  All link data stored in the same link tables should
have been created with reference to the same coordinate system.
 Changing the workspace coordinate system and creating links with
respect to this coordinate system in the same link table will invalidate
previous sets of link data.
