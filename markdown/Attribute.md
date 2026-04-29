# Attribute

The [Attribute]{style="font-weight: bold;"} object is the property
definition of a particular host object. New properties or attributes can
be defined through the use of dynamic attributes.

[Typelib:]{style="font-weight: bold;"}
GMLayout    [ProgID:]{style="font-weight: bold;"} n/a

+-------------------------------------------+--------------------------------------+-----+
| [Properties:]{style="font-weight: bold;"} |                                      |     |
+-------------------------------------------+--------------------------------------+-----+
| AttributeType                             | AttributeTypeConstants               | r   |
+-------------------------------------------+--------------------------------------+-----+
| Type                                      | ObjectType (constants)               | r/w |
+-------------------------------------------+--------------------------------------+-----+
| Value                                     | Double                               | r/w |
+-------------------------------------------+--------------------------------------+-----+
| ValueIsArray                              | Boolean                              | r/w |
+-------------------------------------------+--------------------------------------+-----+

 

+----------------------------------------+------------+
| [Methods:]{style="font-weight: bold;"} |            |
+----------------------------------------+------------+
| GetArrayValue                          | \[out\]    |
|                                        | Variant    |
|                                        | ArrayValue |
+----------------------------------------+------------+
| SetArrayValue                          | \[in\]     |
|                                        | Variant    |
|                                        | ArrayValue |
+----------------------------------------+------------+
