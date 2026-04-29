# ColorScheme / ColorSchemes

[ColorScheme]{style="font-weight: bold;"} object contains an array of
values where each value represents a color used in thematic displays. It
can be one of two types; rotated or ramped.

[Typelib:]{style="font-weight: bold;"} PView    [ProgID:
]{style="font-weight: bold;"}GeoMedia.ColorScheme

  ------------- --------- -----
  Properties:              
  Colors        Variant   r/w
  Name          String    r/w
  Type          Long      r/w
  ------------- --------- -----

[ColorSchemes]{style="font-weight: bold;"} object is a collection of
ColorScheme objects.

+----------------------------------------+--------------------+---+
| Properties:                            |                    |   |
+----------------------------------------+--------------------+---+
| Count                                  | Long               | r |
+----------------------------------------+--------------------+---+

 

+----------------------+-------------+
| Methods:             |             |
+----------------------+-------------+
| Append               | \[in\]      |
|                      | Object      |
|                      | ColorScheme |
+----------------------+-------------+
| Remove               | \[in\]      |
|                      | Variant     |
|                      | index       |
+----------------------+-------------+
