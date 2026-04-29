# Taxonomic System

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension_Information:

Name: Taxonomic_System

Short_Name: taxonsys

z3950 tag: 4028

Type: compound

Rule: Taxonomic_System = 1{[Classification
System/Authority](bp_Classification_System_Authority.htm)}n +

0{[Identification Reference](bp_Identification_Reference.htm)}n +

(1{[Identifier](bp_Identifier.htm)}n) +

[Taxonomic_Procedures](bp_Taxonomic_Procedures.htm) +

0{[Taxonomic Completeness](bp_Taxonomic_Completeness.htm)}1 +

0{[Vouchers](bp_Vouchers.htm)}n

Parent: Taxonomy

Optionality: Mandatory if applicable

Definition: Documentation of taxonomic sources, procedures, and
treatments.

Rationale: The set of data elements contained within this compound
element represent an attempt to provide better documentation of
taxonomic sources, procedures, and treatments as strongly recommended in
the American Institute of Biological Sciences Review to the National
Biological Service on the Content Standard for Non Geospatial Metadata
Workshop, 1995.

Source: National Biological Information Infrastructure (NBII), USGS
Biological Resources Division, FGDC Biological Data Working Group

## Return to {#return-to style="margin-top: 14.00pt; margin-bottom: 0.00pt;"}

[Taxonomy](bp_Taxonomy.htm)
