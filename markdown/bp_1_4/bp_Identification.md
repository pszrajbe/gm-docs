# Identification

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 1.0

Name: Identification Information

Definition: basic information about the data set.

Status: Mandatory

Type: Compound

Short Name: idinfo

Production Rule: Identification_Information =
[Citation](bp_Citation_Information.htm) + 

[Description](../Md_id/md_1_2.htm) +

[Time_Period_of_Content](../Md_id/md_1_3.htm) +

 [Status](../Md_id/md_1_4.htm) +

 0{[Spatial Domain](bp_Spatial_Domain.htm)}1 +

 [Keywords](../Md_id/md_1_6.htm) +

 [0{]{style="font-weight: bold;"}[[Taxonomy]{style="font-weight: bold;"}](bp_Taxonomy.htm)[}1]{style="font-weight: bold;"}
+

 [Access_Constraints](../Md_id/md_1_7.htm) +

 [Use_Constraints](../Md_id/md_1_8.htm) +

 ([Point_of_Contact](../Md_id/md_1_9.htm)) +

 (1{[Data Set Credit](../Md_id/md_1_11.htm)}n) +

 ([Data Set Credit](../Md_id/md_1_11.htm)) +

 ([Security_Information](../Md_id/md_1_12.htm)) +

 ([Native_Data_Set_Environment](../Md_id/md_1_13.htm)) +

 (1{[Cross Reference](../Md_id/md_1_14.htm)}n) +

 [0{]{style="font-weight: bold;"}[[Analytical
Tool]{style="font-weight: bold;"}](bp_Analytical_Tool.htm)[}n]{style="font-weight: bold;"}

FAQ: / Notes: The first eight data elements in the production rule
("Citation" through "Use Constraints") are mandatory. The data producer
must provide this information. The last six data elements ("Point of
Contact" through "Cross Reference") are optional. Information in these
data elements is provided at the discretion of the data producer. The
data elements "Browse Graphic" and "Cross Reference" can be repeated as
many time as necessary.

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

[Metadata](../Md_md/md_0.htm)
