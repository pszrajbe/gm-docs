# StatisticsService

**StatisticsService** supports various statistical analysis techniques
that can be performed on an input recordset.

**Typelib:** PClient    **ProgID:** GeoMedia.StatisticsService

+--------------------------------------+--------------------+----------+
| Properties:                          |                    |          |
+--------------------------------------+--------------------+----------+
| AttributeFieldName                   | String             | r/w      |
+--------------------------------------+--------------------+----------+
| Average                              | Variant            | r        |
+--------------------------------------+--------------------+----------+
| CountAll                             | Long               | r        |
+--------------------------------------+--------------------+----------+
| CountNotNull                         | Long               | r        |
+--------------------------------------+--------------------+----------+
| Maximum                              | Variant            | r        |
+--------------------------------------+--------------------+----------+
| Minimum                              | Variant            | r        |
+--------------------------------------+--------------------+----------+
| Range                                | Variant            | r        |
+--------------------------------------+--------------------+----------+
| Recordset                            | Object             | r/w      |
+--------------------------------------+--------------------+----------+
| StandardDeviation                    | Variant            | r        |
+--------------------------------------+--------------------+----------+
| Sum                                  | Variant            | r        |
+--------------------------------------+--------------------+----------+
| Variance                             | Variant            | r        |
+--------------------------------------+--------------------+----------+

 

+---------------------------------+------------------------------------+
| Methods:                        |                                    |
+---------------------------------+------------------------------------+
| RangesByEqualCount              | \[in, out\] Integer psNumRanges,\  |
|                                 | \[out\]Variant pvMin,\             |
|                                 | \[out\]Variant pvMax,\             |
|                                 | \[out\]Variant pvCount             |
+---------------------------------+------------------------------------+
| RangesByEqualRange              | \[in, out\] Integer psNumRanges,\  |
|                                 | \[in\] Variant vStartValue,\       |
|                                 | \[in\] Variant vEndValue,\         |
|                                 | \[out\] Variant pvMin,\            |
|                                 | \[out\] Variant pvMax,\            |
|                                 | \[out\] Variant pvCount            |
+---------------------------------+------------------------------------+
| RangesByStandardDeviation       | \[in, out\] Integer psNumRanges,\  |
|                                 | \[out\] Variant pvMin,\            |
|                                 | \[out\] Variant pvMax,\            |
|                                 | \[out\] Variant pvCount            |
+---------------------------------+------------------------------------+
