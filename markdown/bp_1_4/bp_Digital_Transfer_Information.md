# Digital Transfer Information

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 6.4.2.1

Name: Digital Transfer Information

Definition: description of the form of the data to be distributed.

Status: Mandatory

Type: Compound

Short Name: digtinfo

Production Rule: Digital_Transfer_Information =
[Format_Name](bp_Format_Name.htm) +

 (\[[Format_Version_Number](../Md_dist/md_6_4_2_1_2.htm) \|
[Format_Version_Date](../Md_dist/md_6_4_2_1_3.htm)\] +

([Format_Specification](../Md_dist/md_6_4_2_1_5.htm)) +

 0{[ASCII File Structure](bp_ASCII_File_Structure.htm)}1+

 ([Format_Information_Content](../Md_dist/md_6_4_2_1_6.htm)) +

 0{[Transfer Size](../Md_dist/md_6_4_2_1_7.htm)} 1 +

 ([Transfer_Size](../Md_dist/md_6_4_2_1_7.htm))

Return to

[Digital Form](../Md_dist/md_6_4_2.htm)
