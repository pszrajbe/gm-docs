# Description of Geographic Extent

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension Information:

Name: Description of Geographic Extent

Short Name: descgeog

z3950 tag: 4112

Type: text

Domain: free text

Parent: Spatial Domain

Optionality: Mandatory

Definition: Short description of the geographic areal domain of the data
set. Examples include, \"Manistee River watershed\", \"extent of 7 ½
minute quads containing any property belonging to Yellowstone National
Park\", or \"ponds and reservoirs larger than 2 acres in Jefferson
County, Colorado\". This is especially important when the extent of the
data set is not well described by the
\"Bounding_Rectangle_Coordinates\".

Rationale: This description is especially important when the extent of
the data set is not well described by the
\"Bounding_Rectangle_Coordinates\", or in the case of data which is not
specifically geospatial, to provide a geographic setting for the item
being documented. Assuming the \"Bounding_Rectangle_Coordinates\" do not
adequately describe the extent of the data set, the discrepancy can be
identified and described in this data element. If the item being
documented is not specifically geospatial, the
\"Bounding_Rectangle_Coordinates\" can define a general polygon, such as
a rectangle around a country, with this
\"Description_of_Geographic_Extent\" element containing a disclaimer
concerning the \"Bounding_Rectangle_Coordinates\" and/or further detail
concerning the geographic area of concern for the item being documented.
For example, a study of the diseases of salmon may not have a specific
geographic extent associated with it, but the salmon involved in the
study were collected in Washington and Oregon states, thus the
\"Bounding_Rectangle_Coordinates\" might form a general rectangle around
the states of Washington and Oregon, but the
\"Description_of_Geographic_Extent\" might describe the fact that the
extent within Washington and Oregon included only certain rivers within
those states.

This data element differs from the standard data element
\"Place_Keyword\" in that it allows a free text description of the
geographic extent, rather than just a list of words or phrases useful as
an index of location names associated with the data set.

Source: National Biological Information Infrastructure (NBII), USGS
Biological Resources Division, FGDC Biological Data Working Group

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

[Spatial Domain](bp_Spatial_Domain.htm)
