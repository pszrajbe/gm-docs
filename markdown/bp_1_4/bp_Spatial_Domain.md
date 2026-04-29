# Spatial Domain

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 1.5

Name: Spatial Domain

Definition: the geographic areal domain of the data set.

Status: Mandatory if Applicable

Type: Compound

Short Name: spdom

Production Rule: Spatial_Domain =
[Description_of_Geographic_Extent](bp_Description_of_Geographic_Extent.htm)[
+]{style="font-weight: bold;"}

[Bounding_Coordinates](bp_Bounding_Coordinates.htm) +

(1{[Data Set G-Polygon](../Md_id/md_1_5_2.htm)}n)

FAQ: / Notes:

Q: Why do the standards allow both "Bounding Coordinates" and "Data Set
G-Polygons"? Why are the "Bounding Coordinates" mandatory, and the "Data
Set G-Polygons" optional?

A: The Purpose of the "Spatial Domain" element is to describe the
"footprint" of the data set. This footprint can be used for spatial
searches in data catalogs and other purposes. Comments received during
the development of the standards recommended requiring the "Bounding
Coordinates" instead of the more demanding (but more exact) "Data Set
G-Polygons". To provide a common means of conducting spatial searches on
all metadata, "Bounding Coordinates" were made mandatory. Many users
indicated a desire to provide the "Data Set G-Polygons" to allow the
results of spatial searches to be more exact, and so the "Data Set
G-Polygon" elements were added as an option.

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

[Identification](bp_Identification.htm)
