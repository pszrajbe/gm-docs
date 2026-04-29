# ToolBarButton / ToolBarButtons

[ToolBarButton ]{style="font-weight: bold;"}refers to a command button
that is part of a ToolBar menu in GeoMedia.

[Typelib:]{style="font-weight: bold;"}
GeoMedia  [ProgID:]{style="font-weight: bold;"} GeoMedia.ToolBarButton

  ---------------- --------- ---
  Properties:                 
  Application      Object    r
  BuiltInCommand   Boolean   r
  CommandID        Long      r
  Description      String    r
  Parent           Object    r
  ToolTip          String    r
  ---------------- --------- ---

[ToolBarButtons]{style="font-weight: bold;"} is a collection of
ToolBarButton objects

+-------------------------------+----------------------------+--------+
| Properties:                   |                            |        |
+-------------------------------+----------------------------+--------+
| Application                   | IDispatch                  | r      |
+-------------------------------+----------------------------+--------+
| Count                         | Long                       | r      |
+-------------------------------+----------------------------+--------+
| Parent                        | IDispatch                  | r      |
+-------------------------------+----------------------------+--------+

 

+------------------+----------------+
| Methods:         |                |
+------------------+----------------+
| Add              | \[in\] Long    |
|                  | nCommandID,\   |
|                  | \[in,          |
|                  | optional\]     |
|                  | Variant        |
|                  | vBeforeIndex,\ |
|                  | \[in,          |
|                  | optional\]     |
|                  | Variant        |
|                  | vAfterIndex    |
+------------------+----------------+
| Item             | \[in\] long    |
|                  | nIndex         |
+------------------+----------------+
| Remove           | \[in\] long    |
|                  | nIndex         |
+------------------+----------------+
