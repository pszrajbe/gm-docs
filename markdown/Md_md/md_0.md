# Metadata

# [FGDC Content Standard for Digital Geospatial Metadata]{style="font-style: italic; font-weight: normal;"}

Section: 0

Name: Metadata

Definition: Data about the content, quality, condition, and other
characteristics of data.

Status: Mandatory

Type: Compound

Short Name: Metadata

Production Rule: Metadata =
[Identification_Information](../Md_id/md_1_0.htm)

 + 0{[Data Quality Information](../Md_dq/md_2_0.htm)}1

 + 0{[Spatial Data Organization Information](../Md_sdo/md_3_0.htm)}1

 + 0{[Spatial Reference Information](../Md_sr/md_4_0.htm)}1

 + 0{[Entity and Attribute Information](../Md_ea/md_5_0.htm)}1

 + 0{[Distribution Information](../Md_dist/md_6_0.htm)}1

 + [Metadata_Reference_Information](../Md_ref/md_7_0.htm)

FAQ: / Notes: Only the first field, Identification Information, and last
field, Metadata Reference Information, are mandatory. The data producer
must provide this information. The other fields, Data Quality
Information, Spatial Data Organization Information, Spatial Reference
Information, Entity and Attribute Information, and Distribution
Information are mandatory if applicable. If the data set being described
exhibits any of these characteristics, then the producer is required to
provide the information needed to describe the characteristic.
