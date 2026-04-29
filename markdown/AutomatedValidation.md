#### Automated Validation {#t341671 .heading4}

**Automated Validation** allows you to create, edit, save, and execute
advanced connectivity rules and geometry rules.  After you create the
rules, you save them as a group to a validation rule set XML file.  You
then execute the rule set file to validate features.  The processing
results for each rule in the rule set are stored in a separate queue.
 Connectivity rules are stored in [![](arrowright.gif){#i386656
.expandicon border="0"}static
queues](javascript:toggleBlock('386656') "Clearing QE tables workflow"){#h386656
.expandingblocktemplate target="_self"}, and geometry rules are stored
in dynamic queues.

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
