#### Validate Attributes {#t341658 .heading4}

**Validate Attributes** allows you to select an attribute validation
rule set and execute the rules against a list of selected feature
classes.  You can choose to output the features that have attribute
anomalies to a [![](arrowright.gif){#i386656 .expandicon
border="0"}static
queue](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
.expandingblocktemplate target="_self"} for review in Queued Edit.  You
can also choose to output the results to a log file.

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
