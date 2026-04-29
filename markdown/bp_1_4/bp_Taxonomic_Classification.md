# Taxonomic Classification

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension_Information:

Name: Taxonomic_Classification

Short_Name: taxoncl

z3950 tag:

Type: compound

Rule: Taxonomic_Classification =
[Taxon_Rank_Name](bp_Taxon_Rank_Name.htm) +

[Taxon_Rank_Value](bp_Taxon_Rank_Value.htm) +

(0{[Applicable Common Name](bp_Applicable_Common_Name.htm)}n) +

0{[Taxonomic Classification](bp_Taxonomic_Classification.htm)}n

Parent: Taxonomy

Parent: Taxonomic_Classification

Definition: Information about the range of taxa addressed in the data
set or collection. It is recommended that one provide information
starting from the taxonomic rank of kingdom, to a level which reflects
the data set or collection being documented. The levels of Kingdom,
Division/Phylum, Class, Order, Family, Genus, and Species should be
included as ranks as appropriate. For example, if the data set deals
with the species "red maple" or Acer rubrum var. rubrum, then the
contents might look like the following:

Taxonomic_Classification:

Taxon_Rank_Name: Kingdom

Taxon_Rank_Value: Plantae

Applicable_Common_Name: plants

Taxonomic_Classification:

Taxon_Rank_Name: Division

Taxon_Rank_Value: Magnoliaphyta

Taxonomic_Classification:

Taxon_Rank_Name: Class

Taxon_Rank_Value: Magnoliopsida

Taxonomic_Classification:

Taxon_Rank_Name: Subclass

Taxon_Rank_Value: Rosidae

Taxonomic_Classification:

Taxon_Rank_Name: Order

Taxon_Rank_Value: Sapindales

Taxonomic_Classification:

Taxon_Rank_Name: Family

Taxon_Rank_Value: Aceraceae

Applicable_Common_Name: maples

Taxonomic_Classification:

Taxon_Rank_Name: Genus

Taxon_Rank_Value: Acer

Applicable_Common_Name: maples

Taxonomic_Classification:

Taxon_Rank_Name: Species

Taxon_Rank_Name: Acer rubrum var. rubrum

Applicable_Common_Name: red maple

If the data set pertains to many species, then the
Taxonomic_Classification structure can be built by adding additional
families under the Taxonomic_Classification rank of order.

If the taxon of interest is undefined at any taxonomic rank, omit that
rank from the structure. (One authority for this information is the
Integrated Taxonomic Information System (ITIS) located at:
"http://www.itis.usda.gov/plantproj/itis/").

Rationale: To provide the capability to describe precisely the taxa
addressed in the data set or collection. This can be accomplished using
a hierarchical structure to specify from Kingdom down to the appropriate
taxonomic level.

Source: National Biological Information Infrastructure (NBII), USGS
Biological Resources Division, FGDC Biological Data Working Group

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

## [[Taxonomy]{style="font-weight: normal;"}](bp_Taxonomy.htm)[ ]{style="font-weight: normal;"} {#taxonomy style="margin-bottom: 0.00pt;"}
