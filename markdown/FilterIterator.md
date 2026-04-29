# FilterIterator

The **FilterIterator** extension is a **GRecordset** extension that
offers iteration through the contents of a recordset, based on attribute
and/or spatial filtering and sorting criteria.

**Typelib:** PClient   **ProgID:** FilterIterator

+----------------------------------------+-------------------+-----+
| Properties:                            |                   |     |
+----------------------------------------+-------------------+-----+
| AttributeFilter                        | String            | r/w |
+----------------------------------------+-------------------+-----+
| AttributeFilterArguments               | Variant array of  | w   |
|                                        | Variant           |     |
+----------------------------------------+-------------------+-----+
| BOF                                    | Boolean           | r   |
+----------------------------------------+-------------------+-----+
| EOF                                    | Boolean           | r   |
+----------------------------------------+-------------------+-----+
| GeometryFieldName                      | String            | r/w |
+----------------------------------------+-------------------+-----+
| RangeOfAllGeometry                     | Variant, safe     | r   |
|                                        | array of four     |     |
|                                        | doubles           |     |
|                                        | representing      |     |
|                                        | LowX, LowY,       |     |
|                                        | HighX, HighY      |     |
+----------------------------------------+-------------------+-----+
| RangeOfCurrentGeometry                 | Variant, safe     | r   |
|                                        | array of four     |     |
|                                        | doubles           |     |
|                                        | representing      |     |
|                                        | LowX, LowY,       |     |
|                                        | HighX, HighY      |     |
+----------------------------------------+-------------------+-----+
| RangeOfSpatialFilter                   | Variant, safe     | r/w |
|                                        | array of four     |     |
|                                        | doubles           |     |
|                                        | representing      |     |
|                                        | LowX, LowY,       |     |
|                                        | HighX, HighY or   |     |
|                                        | safe array of     |     |
|                                        | four variants     |     |
|                                        | that contains     |     |
|                                        | doubles.          |     |
+----------------------------------------+-------------------+-----+
| RecordCount                            | Long              | r   |
+----------------------------------------+-------------------+-----+
| SortKeys                               | SortKeys Object   | r   |
+----------------------------------------+-------------------+-----+

 

+------------------------+--------------------------+
| Methods:               |                          |
+------------------------+--------------------------+
| EstimatePerformance    | \[out\] Double           |
|                        | \*plEstimatedPerformance |
+------------------------+--------------------------+
| MoveFirst              |                          |
+------------------------+--------------------------+
| MoveLast               |                          |
+------------------------+--------------------------+
| MoveNext               |                          |
+------------------------+--------------------------+
| MovePrevious           |                          |
+------------------------+--------------------------+

 
