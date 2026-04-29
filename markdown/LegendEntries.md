# LegendEntries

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
|                                     | \[out,ret\] Object  |     |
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
