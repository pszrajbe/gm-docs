# GMPlacementControl

[GMPlacementControl ]{style="font-weight: bold;"}is an OLE control that
assists in the process of selecting a feature class prior to digitizing
a new instance in the mapview.

[Typelib: ]{style="font-weight: bold;"}PControl 
[ProgID:]{style="font-weight: bold;"} GMControl.GMPlacementControl

+-----------------------------------------+------------------+-----+
| Properties:                             |                  |     |
+-----------------------------------------+------------------+-----+
| Document                                | Variant          | r/w |
+-----------------------------------------+------------------+-----+
| EnableFeatureSelection                  | Boolean          | r/w |
+-----------------------------------------+------------------+-----+
| Font                                    | Font             | r/w |
+-----------------------------------------+------------------+-----+
| FullName                                | Boolean          | r/w |
+-----------------------------------------+------------------+-----+
| GeometryTypesVisible                    | Integer          | r/w |
+-----------------------------------------+------------------+-----+
| HWnd                                    | Integer          | r   |
+-----------------------------------------+------------------+-----+

 

+-------------------------+--------------------+
| Methods:                |                    |
+-------------------------+--------------------+
| SetDefaults             | \[in\] String      |
|                         | FeatureClassName,\ |
|                         | \[in\] String      |
|                         | ConnectionName     |
+-------------------------+--------------------+
| ShowAboutBox            |                    |
+-------------------------+--------------------+
