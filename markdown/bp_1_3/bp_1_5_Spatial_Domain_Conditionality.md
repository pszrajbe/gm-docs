# 1.5 Spatial Domain

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Within this profile, the element "Spatial_Domain" has been redefined as
mandatory if applicable.

Identification_Information =

Citation +

Description +

Time_Period_of_Content +

Status +

[0{]{style="font-weight: bold;"}Spatial_Domain[}1
]{style="font-weight: bold;"}+

Keywords +

0{Taxonomy}1 +

Access_Constraints +

Use_Constraints +

(Point_of_Contact) +

(1{Browse_Graphic}n) +

(Data_Set_Credit) +

(Security_Information) +

(Native_Data_Set_Environment) +

(1{Cross_Reference}n) [+]{style="font-weight: bold;"}

0{Analytical_Tool}n

Conditionality_Change:

Name: Spatial_Domain

Short_Name: spdom

Type: compound

Parent: Identification_Information

Optionality: [mandatory if applicable]{style="font-weight: bold;"}

Definition: the geographic areal domain of the data set.

Rationale:

Many biological datasets are not in any manner related to maps, or
geospatial location. They neither contain geospatial references nor are
they collected in a geospatial location that is relevant to their use or
interpretation. Laboratory studies would be examples of non-geospatial
datasets (e.g., a laboratory study of reproductive behavior in response
to temperature change, or controlled toxicity testing on fish, aquatic
larvae, and invertebrates, or environmental enrichment data for
non-human primates). Having non-geospatial datasets returned as products
of a spatial search would be inaccurate, a misrepresentation of the
datasets, and would degrade the utility of the National Spatial Data
Infrastructure. For these reasons, the Spatial_Domain element becomes
\"mandatory-if-applicable\" within this profile. Under this designation,
the element Spatial_Domain would continue to be mandatory if the dataset
or information product being documented is geospatial; only if the
dataset or information product does not display the characteristic of
geospatial extent would the requirement for Spatial_Domain be waived.

Source:

National Biological Information Infrastructure (NBII), USGS Biological
Resources Division, FGDC Biological Data Working Group
