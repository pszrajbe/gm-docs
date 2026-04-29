# GMProperties

The **GMProperties** interface is an expansion of the standard
**ExtendedPropertySet** interface, but with the **SetValue** and
**GetValue** methods of that interface marked as hidden. The purpose of
this is to phase out the use of the **ExtendedPropertySet** interface,
and encourage the use instead of the more robust capabilities provided
by the **GMProperties** interface.

**Typelib:** PClient  **ProgID:** GeoMedia.GMProperties

+----------------------------------------------+---------------+---+
| **Properties:**                              |               |   |
+----------------------------------------------+---------------+---+
| Count                                        | Long          | r |
+----------------------------------------------+---------------+---+
| Item                                         | \[in\]        |   |
|                                              | Variant       |   |
|                                              | vIndex        |   |
+----------------------------------------------+---------------+---+

 

+--------------------------------+-------------+
| **Methods:**                   |             |
+--------------------------------+-------------+
| Append                         | \[in\]      |
|                                | GMProperty  |
|                                | Object      |
|                                | pGMProperty |
+--------------------------------+-------------+
| Remove                         | \[in\]      |
|                                | Variant     |
|                                | vIndex\     |
|                                | \[ret\]     |
|                                | GMProperty  |
|                                | Object      |
|                                | Return      |
+--------------------------------+-------------+

+-----------------------------------+-----------------------------------+
| **Events:**                       |                                   |
+-----------------------------------+-----------------------------------+
| Change                            | \[in\] String Name,\              |
|                                   | \[in\] Variant Value,\            |
|                                   | \[in\] Short changeType           |
+-----------------------------------+-----------------------------------+

 
