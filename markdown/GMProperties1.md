# GMProperties

The **GMProperties** control provides an automated mechanism to review
or edit the properties of a record within a **GRecordset**. It displays
two tabs that carry general and attribute information, respectively. The
control is used in the **Select Set Properties** and **Insert Feature**
commands. The **GMProperties** control has a public automation interface
that can be used by command writers and customizers in the application.

**Typelib:** PControl  **ProgID:** PropertiesCtl.GMProperties

+----------------------------------------------+---------------+-----+
| Properties:                                  |               |     |
+----------------------------------------------+---------------+-----+
| Bookmark                                     | Bookmark      | r/w |
+----------------------------------------------+---------------+-----+
| Enabled                                      | Boolean       | r/w |
+----------------------------------------------+---------------+-----+
| Font                                         | Font Object   | r/w |
+----------------------------------------------+---------------+-----+
| hWind                                        | Long          | r   |
+----------------------------------------------+---------------+-----+
| NewRecord                                    | Boolean       | r/w |
+----------------------------------------------+---------------+-----+
| ReadOnly                                     | Boolean       | r/w |
+----------------------------------------------+---------------+-----+
| Recordset                                    | GRecordset    | r/w |
|                                              | Object        |     |
+----------------------------------------------+---------------+-----+
| TabOnTop                                     | Long          | r/w |
+----------------------------------------------+---------------+-----+
| TabsEnabled                                  | Long          | r/w |
+----------------------------------------------+---------------+-----+

 

+--------------------------------+--------+
| Methods:                       |        |
+--------------------------------+--------+
| AttributeGeneralAttribute      | \[in\] |
|                                | String |
|                                | Name,\ |
|                                | \[in\] |
|                                | String |
|                                | Value  |
+--------------------------------+--------+
| ClearGeneralAttributes         |        |
+--------------------------------+--------+
| Refresh                        |        |
+--------------------------------+--------+
| ShowAboutBox                   |        |
+--------------------------------+--------+

+-----------------------------------+-----------------------------------+
| Events:                           |                                   |
+-----------------------------------+-----------------------------------+
| FieldChanged                      | \[in\] GField Object Field,\      |
|                                   | \[in\] String Value               |
+-----------------------------------+-----------------------------------+

 
