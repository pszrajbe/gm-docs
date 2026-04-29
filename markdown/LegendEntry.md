# LegendEntry / LegendEntries

The **LegendEntry** object is the standard legend entry for vector data
(point, line, area, compound, and graphics text).

**Typelib:** PView   **ProgID:** GeoMedia.LegendEntries

+:-----------------------+:------------------------------------+:------+
| Properties:            |                                     |       |
+------------------------+-------------------------------------+-------+
| CachedRecordset        | GRecordset Object                   | r     |
+------------------------+-------------------------------------+-------+
| DisplayEntries         | LegendEntries Object                | r     |
+------------------------+-------------------------------------+-------+
| DisplayMode            | Long                                | r/w   |
+------------------------+-------------------------------------+-------+
| DisplayParent          | Object                              | r     |
+------------------------+-------------------------------------+-------+
| GeometryCount          | Long                                | r     |
+------------------------+-------------------------------------+-------+
| GeometryFieldName      | String                              | r/w   |
+------------------------+-------------------------------------+-------+
| GroupEntries           | LegendEntries Object                | r     |
+------------------------+-------------------------------------+-------+
| GroupParent            | Object                              | r     |
+------------------------+-------------------------------------+-------+
| InputRecordset         | GRecordset Object                   | r/w   |
+------------------------+-------------------------------------+-------+
| IsLeafEntry            | Boolean                             | r     |
+------------------------+-------------------------------------+-------+
| Locatable              | Boolean                             | r/w   |
+------------------------+-------------------------------------+-------+
| Name                   | String                              | r/w   |
+------------------------+-------------------------------------+-------+
| PropertySet            | GMProperties Object                 | r     |
+------------------------+-------------------------------------+-------+
| Purpose                | LegendEntryPurposeConstants         | r/w   |
+------------------------+-------------------------------------+-------+
| RecordCount            | Long                                | r     |
+------------------------+-------------------------------------+-------+
| Selected               | Boolean                             | r/w   |
+------------------------+-------------------------------------+-------+
| Status                 | Long                                | r/w   |
+------------------------+-------------------------------------+-------+
| Style                  | Style Object                        | r/w   |
+------------------------+-------------------------------------+-------+

 

+:---------------------+:------------+
| Methods:             |             |
+----------------------+-------------+
| Copy                 | \[out,ret\] |
|                      | LegendEntry |
|                      | ReturnValue |
+----------------------+-------------+
| DisplayCopy          | \[our,ret\] |
|                      | LegendEntry |
|                      | ReturnValue |
+----------------------+-------------+
| GetDisplayScaleRange | \[out\]     |
|                      | Long        |
|                      | dMinimum,\  |
|                      | \[out\]     |
|                      | Long        |
|                      | dMaximum    |
+----------------------+-------------+
| GroupCopy            | \[out,ret\] |
|                      | LegendEntry |
|                      | ReturnValue |
+----------------------+-------------+
| LoadData             |             |
+----------------------+-------------+
| SetDisplayScaleRange | \[in\]      |
|                      | Double      |
|                      | dMinimum,\  |
|                      | \[in\]      |
|                      | Double      |
|                      | dMaximum    |
+----------------------+-------------+

The **LegendEntries** object is a collection of legend entry objects
that comprise a legend.

**Typelib:** PView   **ProgID:** GeoMedia.LegendEntries

+:------------------------------------+:--------------------+:----+
| Properties:                         |                     |     |
+-------------------------------------+---------------------+-----+
| AccessMode                          | LegendEntriesAccess | r/w |
|                                     | Constants           |     |
+-------------------------------------+---------------------+-----+
| Count                               | Long                | r   |
+-------------------------------------+---------------------+-----+
| Item                                | \[in\] Variant      | r   |
|                                     | vIndex,\            |     |
|                                     | \[ret\] Object      |     |
|                                     | ReturnValue         |     |
+-------------------------------------+---------------------+-----+
| Parent                              | Object              | r   |
+-------------------------------------+---------------------+-----+

 

+------------------+-----------------+
| Methods:         |                 |
+------------------+-----------------+
| Append           | \[in\] Object   |
|                  | LegendEntry,\   |
|                  | \[in,optional\] |
|                  | Variant         |
|                  | BeforeIndex,\   |
|                  | \[in,optional\] |
|                  | Variant         |
|                  | AfterIndex      |
+------------------+-----------------+
| Move             | \[in\] Object   |
|                  | LegendEntry,\   |
|                  | \[in,optional\] |
|                  | Variant         |
|                  | BeforeIndex,\   |
|                  | \[in,optional\] |
|                  | Variant         |
|                  | AfterIndex      |
+------------------+-----------------+
| Remove           | \[in,out\]      |
|                  | Variant index   |
+------------------+-----------------+
