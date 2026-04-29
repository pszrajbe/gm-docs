# GMJoinProperties

[GMJoinProperties ]{style="font-weight: bold;"}is an OLE control that
consists of several list boxes and options that [facilitate the creation
of joins between database
tables. ]{style="margin-top: 0; margin-bottom: 0;"}

[Typelib: ]{style="font-weight: bold;"}PControl 
[ProgID:]{style="font-weight: bold;"} GMControl.GMJoinProperties

+-------------------------------------+------------------------+-----+
| Properties:                         |                        |     |
+-------------------------------------+------------------------+-----+
| HWnd                                | Integer                | r   |
+-------------------------------------+------------------------+-----+
| LeftInputRecordset                  | GRecordset             | r/w |
+-------------------------------------+------------------------+-----+
| OutputRecordset                     | GRecordset             | r/w |
+-------------------------------------+------------------------+-----+
| RightInputRecordset                 | GRecordset             | r/w |
+-------------------------------------+------------------------+-----+

 

+-------------------------------+--------------+
| Methods:                      |              |
+-------------------------------+--------------+
| RaiseAnException              | \[in\]       |
|                               | Integer      |
|                               | lErrorNumber |
+-------------------------------+--------------+
| ShowAboutBox                  |              |
+-------------------------------+--------------+
