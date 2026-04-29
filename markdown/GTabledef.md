# GTabledef / GTabledefs

The [GTableDef]{style="font-weight: bold;"} defines the structure of a
GDO database table.

[Typelib:]{style="font-weight: bold;"} PClient    
[ProgID:]{style="font-weight: bold;"} n/a

+---------------------------------+-----------------------+-----+
| Properties:                     |                       |     |
+---------------------------------+-----------------------+-----+
| DateCreated                     | Variant               | r   |
+---------------------------------+-----------------------+-----+
| GFields                         | Object                | r   |
+---------------------------------+-----------------------+-----+
| Gindexes                        | Object                | r   |
+---------------------------------+-----------------------+-----+
| LastUpdated                     | Variant               | r   |
+---------------------------------+-----------------------+-----+
| Name                            | String                | r/w |
+---------------------------------+-----------------------+-----+
| RecordCount                     | Long                  | r   |
+---------------------------------+-----------------------+-----+
| Updatable                       | Boolean               | r   |
+---------------------------------+-----------------------+-----+

 

+----------------------+-----------------+
| Methods:             |                 |
+----------------------+-----------------+
| CreateField          | \[in,optional\] |
|                      | Variant Name,\  |
|                      | \[in,optional\] |
|                      | Variant Type,\  |
|                      | \[in,optional\] |
|                      | Variant Size,\  |
|                      | \[out,retval\]  |
|                      | Object ppField  |
+----------------------+-----------------+
| CreateIndex          | \[in,optional\] |
|                      | Variant Name,\  |
|                      | \[out,retval\]  |
|                      | Object ppIndex  |
+----------------------+-----------------+
| GetExtension         | \[in\] String   |
|                      | name,\          |
|                      | \[out,retval\]  |
|                      | Object          |
|                      | ppGExtension    |
+----------------------+-----------------+

[GTableDefs]{style="font-weight: bold;"} is a collection of GTableDef
objects.

+---------------------------------------+--------------------+---+
| Properties:                           |                    |   |
+---------------------------------------+--------------------+---+
| Count                                 | Long               | r |
+---------------------------------------+--------------------+---+

 

+----------------------------+---------+
| Methods:                   |         |
+----------------------------+---------+
| Append                     | \[in\]  |
|                            | Object  |
|                            | Field   |
+----------------------------+---------+
| Delete                     | \[in\]  |
|                            | String  |
|                            | Name    |
+----------------------------+---------+
| Item                       | \[in\]  |
|                            | Variant |
|                            | vIndex  |
+----------------------------+---------+
