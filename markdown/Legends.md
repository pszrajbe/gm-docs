# Legend / Legends

The **Legend** object now exclusively manages the display of data and
offers no user interface.

**Typelib:** PView     **ProgID:** GeoMedia.Legend

+----------------------------------+-----------------------+-----+
| Properties:                      |                       |     |
+----------------------------------+-----------------------+-----+
| DisplayEntries                   | LegendEntries Object  | r   |
+----------------------------------+-----------------------+-----+
| GroupEntries                     | LegendEntries Object  | r   |
+----------------------------------+-----------------------+-----+
| LegendEntries                    | LegendEntries Object  | r   |
+----------------------------------+-----------------------+-----+
| Name                             | String                | r/w |
+----------------------------------+-----------------------+-----+
| Parent                           | Object                | r   |
+----------------------------------+-----------------------+-----+
| PropertySet                      | GMProperties Object   | r   |
+----------------------------------+-----------------------+-----+

 

+------------------------+-------------+
| Methods:               |             |
+------------------------+-------------+
| Copy                   | \[ret\]     |
|                        | Legend      |
|                        | ReturnValue |
+------------------------+-------------+

 

+:----------------------------------+:----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| AfterLegendChange                 | \[in\] Integer shChangeType\      |
|                                   | \[in\] Boolean bCancel            |
+-----------------------------------+-----------------------------------+
| AfterLegendEntryAppend            | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] Boolean bCancel            |
+-----------------------------------+-----------------------------------+
| AfterLegendEntryChange            | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] Integer shChangeType\      |
|                                   | \[in\] Boolean bCancel            |
+-----------------------------------+-----------------------------------+
| AfterLegendEntryMove              | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] LegendEntries              |
|                                   | objLegendEntries\                 |
|                                   | \[in\] Long lIndex\               |
|                                   | \[in\] Boolean bCancel            |
+-----------------------------------+-----------------------------------+
| AfterLegendEntryRemove            | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] LegendEntries              |
|                                   | objLegendEntries\                 |
|                                   | \[in\] Long lIndex\               |
|                                   | \[in\] Boolean bCancel            |
+-----------------------------------+-----------------------------------+
| BeforeLegendChange                | \[in\] Integer shChangeType\      |
|                                   | \[out\] Boolean bCancel           |
+-----------------------------------+-----------------------------------+
| BeforeLegendEntryAppend           | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] LegendEntries              |
|                                   | objLegendEntries\                 |
|                                   | \[in\] Long lIndex\               |
|                                   | \[out\] Boolean bCancel           |
+-----------------------------------+-----------------------------------+
| BeforeLegendEntryChange           | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] Integer shChangeType\      |
|                                   | \[out\] Boolean bCancel           |
+-----------------------------------+-----------------------------------+
| BeforeLegendEntryMove             | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[in\] LegendEntries              |
|                                   | objLegendEntries\                 |
|                                   | \[in\] Long lIndex\               |
|                                   | \[out\] Boolean bCancel           |
+-----------------------------------+-----------------------------------+
| BeforeLegendEntryRemove           | \[in\] LegendEntry                |
|                                   | objLegendEntry\                   |
|                                   | \[out\] Boolean bCancel           |
+-----------------------------------+-----------------------------------+

 

**Legends** object is a collection of Legend objects.

+--------------------------------------+--------------------+---+
| Properties:                          |                    |   |
+--------------------------------------+--------------------+---+
| Count                                | Long               | r |
+--------------------------------------+--------------------+---+

 

+--------------------------+------------+
| Methods:                 |            |
+--------------------------+------------+
| Append                   | \[in\]     |
|                          | Legend     |
|                          | pObject    |
+--------------------------+------------+
| Remove                   | \[in,out\] |
|                          | Variant    |
|                          | Index      |
+--------------------------+------------+
