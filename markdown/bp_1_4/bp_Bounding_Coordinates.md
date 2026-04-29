# Bounding Coordinates

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 1.5.1

Name: Bounding Coordinates

Definition: the limits of coverage of a data set expressed by latitude
and longitude values in the order western-most, eastern-most,
northern-most, and southern-most. For data sets that include a complete
band of latitude around the earth, the "West Bounding Coordinate" shall
be assigned the value -180.0, and the "East Bounding Coordinate" shall
be assigned the value 180.0

Status: Mandatory

Type: Compound

Short Name: bounding

Production Rule: Bounding_Coordinates =
[West_Bounding_Coordinate](../Md_id/md_1_5_1_1.htm) +

 [East_Bounding Coordinate](../Md_id/md_1_5_1_2.htm) +

 [North_Bounding_Coordinate](../Md_id/md_1_5_1_3.htm) +

 [South_Bounding_Coordinate](../Md_id/md_1_5_1_4.htm) +

 [(]{style="font-weight: bold;"}[[Altitude_Minimum]{style="font-weight: bold;"}](bp_Elevation_Minimum.htm)[)
+]{style="font-weight: bold;"}

[(]{style="font-weight: bold;"}[[Altitude_Maximum]{style="font-weight: bold;"}](bp_Elevation_Maximum.htm)[)]{style="font-weight: bold;"}

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

[Spatial Domain](bp_Spatial_Domain.htm)
