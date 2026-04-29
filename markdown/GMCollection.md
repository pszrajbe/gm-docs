# GMCollection

The [GMCollection]{style="font-weight: bold"} object is a generic
collection object.

[Typelib:]{style="font-weight: bold;"}
PClient   [ProgID:]{style="font-weight: bold;"} GeoMedia.GMCollection

+-------------------------------------------+-----------------------------------+-----+
| [Properties:]{style="font-weight: bold;"} |                                   |     |
+-------------------------------------------+-----------------------------------+-----+
| Count                                     | Long                              | r   |
+-------------------------------------------+-----------------------------------+-----+
| Item                                      | Variant\                          | r/w |
|                                           | \[in\] Variant Index              |     |
+-------------------------------------------+-----------------------------------+-----+

 

+----------------------------------------+----------------+
| [Methods:]{style="font-weight: bold;"} |                |
+----------------------------------------+----------------+
| Add                                    | \[in\] Variant |
|                                        | Item,\         |
|                                        | \[in\] Variant |
|                                        | Key,\          |
|                                        | \[in\] Variant |
|                                        | Before,\       |
|                                        | \[in\] Variant |
|                                        | After          |
+----------------------------------------+----------------+
| Remove                                 | \[in\] Variant |
|                                        | Index\         |
|                                        | \[out,retval\] |
|                                        | Variant        |
|                                        | RemovedItem    |
+----------------------------------------+----------------+
