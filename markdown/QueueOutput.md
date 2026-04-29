# GMQueueOutput

The [GMQueueOutput]{style="font-weight: bold;"} object control provides
a consistent interface for queue creation.

[Typelib:]{style="font-weight: bold;"} GMControl
[ProgID:]{style="font-weight: bold;"} GMQueueOutput

+-----------------------------------------------+---------------+------+
| Properties:                                   |               |      |
+-----------------------------------------------+---------------+------+
| AdditionalGeometryFieldNames                  | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| Application                                   | GeoMedia      | r/w  |
|                                               | Application   |      |
|                                               | Object        |      |
+-----------------------------------------------+---------------+------+
| ConnectionName                                | String        | r/w  |
+-----------------------------------------------+---------------+------+
| Creator                                       | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| DscFieldName                                  | String        | r/w  |
+-----------------------------------------------+---------------+------+
| Enabled                                       | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| InputRecordset                                | GRecordset    | r/w  |
+-----------------------------------------------+---------------+------+
| NonDisplayableFieldNames                      | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| NonLocatableFieldNames                        | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| Overwrite                                     | Boolean       | r/w  |
+-----------------------------------------------+---------------+------+
| QueueName                                     | String        | r/w  |
+-----------------------------------------------+---------------+------+
| QueueType                                     | enum type     | r/w  |
+-----------------------------------------------+---------------+------+
| ReadOnlyFieldNames                            | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| StatusFieldName                               | String        | r/w  |
+-----------------------------------------------+---------------+------+
| StatusList                                    | Variant       | r/w  |
+-----------------------------------------------+---------------+------+
| UseForMBRGeometryFieldNames                   | Variant       | r/w  |
+-----------------------------------------------+---------------+------+

 

+----------------------------------------+-----------------------+
| Methods:                               |                       |
+----------------------------------------+-----------------------+
| CreateSubQueueByAttributeFilter        | \[in\] String         |
|                                        | SubQueueName,\        |
|                                        | \[in\] String Qname,\ |
|                                        | \[in\] String         |
|                                        | AttributeFilter       |
+----------------------------------------+-----------------------+
| CreateSubQueueBySpatialFilter          | \[in\] String         |
|                                        | SubQueueName,\        |
|                                        | \[in\] String Qname,\ |
|                                        | \[in\] Variant        |
|                                        | SpatialFilterGeometry |
+----------------------------------------+-----------------------+
| DeleteQueue                            | \[in\] String Qname\  |
|                                        |                       |
+----------------------------------------+-----------------------+
| Execute                                |                       |
+----------------------------------------+-----------------------+
| GenerateUniqueQueueName                | \[in\] String         |
|                                        | strSeedQueueName      |
+----------------------------------------+-----------------------+
| StartQueuedEditControl                 | \[in\] String         |
|                                        | ActiveQueueName       |
+----------------------------------------+-----------------------+

 

[Related Topics:]{style="font-weight: bold;"}

[GMQueuedEditControl](QueuedEditControl.htm)

 
