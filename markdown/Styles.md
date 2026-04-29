# Styles

The **Styles** collection object supplies named styles to the user. The
**Styles** collection object is a homogeneous collection of
**StyleDefinition** objects.

**Typelib:** PView  **ProgID:** GeoMedia.Styles

+:----------------------+:----------------------+:----------------------+
| **Properties:**       |                       |                       |
+-----------------------+-----------------------+-----------------------+
| Count                 | Long                  | r                     |
+-----------------------+-----------------------+-----------------------+
| Item                  | \[in\] Variant        |                       |
|                       | vIndex,\              |                       |
|                       | \[ret\]               |                       |
|                       | SyleDefinition        |                       |
|                       | ReturnValue           |                       |
+-----------------------+-----------------------+-----------------------+

 

+-----------------------------------+-----------------------------------+
| **Methods:**                      |                                   |
+-----------------------------------+-----------------------------------+
| Append                            | \[in\] StyleDefinition            |
|                                   | objStyleDefinition                |
+-----------------------------------+-----------------------------------+
| Remove                            | \[in\] Variant vIndex\            |
|                                   | \[ret\] StyleDefinition           |
|                                   | ReturnValue                       |
+-----------------------------------+-----------------------------------+
