# MasterLegend

The [MasterLegend]{style="font-weight: bold;"} object contains legend
entries that serve as templates that control the feature symbology in
the mapview. If a "railroad" legend entry is added to the MasterLegend
with a hatched PatternedLinearStyle then all queries or feature class
entries in the mapview will be displayed with the same hatched style.
This object is available only in the GeoMedia framework.

[Typelib:]{style="font-weight: bold;"} PView    
[ProgID:]{style="font-weight: bold;"} GeoMedia.Legend

+----------------------------------+---------------------+-------------+
| Properties:                      |                     |             |
+----------------------------------+---------------------+-------------+
| AutoFit                          | Boolean             | r/w         |
+----------------------------------+---------------------+-------------+
| BackColor                        | Long                | r/w         |
+----------------------------------+---------------------+-------------+
| Height                           | Long                | r/w         |
+----------------------------------+---------------------+-------------+
| Left                             | Long                | r/w         |
+----------------------------------+---------------------+-------------+
| LegendEntries                    | Object              | r           |
+----------------------------------+---------------------+-------------+
| Name                             | String              | r/w         |
+----------------------------------+---------------------+-------------+
| Statistics                       | Boolean             | r/w         |
+----------------------------------+---------------------+-------------+
| TitleBar                         | Boolean             | r/w         |
+----------------------------------+---------------------+-------------+
| ToolTips                         | Boolean             | r/w         |
+----------------------------------+---------------------+-------------+
| Top                              | Long                | r/w         |
+----------------------------------+---------------------+-------------+
| Visible                          | Boolean             | r/w         |
+----------------------------------+---------------------+-------------+
| Width                            | Long                | r/w         |
+----------------------------------+---------------------+-------------+

 

+------------------------+----------+
| Methods:               |          |
+------------------------+----------+
| Copy                   | \[out\]  |
|                        | Object   |
|                        | ppLegend |
+------------------------+----------+
| Fit                    |          |
+------------------------+----------+
| Refresh                |          |
+------------------------+----------+
