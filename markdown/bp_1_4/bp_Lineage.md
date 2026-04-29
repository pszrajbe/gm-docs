# Lineage

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 2.5

Name: Lineage

Definition: information about the events, parameters, and source data
which constructed the data set, and information about the responsible
parties.

Status: Mandatory

Type: Compound

Short Name: lineage

Production Rule: Lineage =
0{[Source_Information](../Md_dq/md_2_5_1.htm)}n

 + 1{[Process_Step](../Md_dq/md_2_5_2.htm)}n

 +0{[Methodology](bp_Methodology.htm)}n

FAQ: / Notes:

Q: What does STDS say about lineage?

A: The lineage portion of a quality report shall include a description
of the source material from which the data were derived and the methods
of derivation, including all transformations involved in producing the
final digital files. The description shall include the dates of the
source material and the dates of ancillary information used for update.
The date assigned to a source shall reflect the date that the
information corresponds to the ground; however, if this date is not
known, then a date of publication may be used, if declared as such.

Any data base created by merging information obtained from distinct
sources shall be described in sufficient detail to identify the actual
source for each element in the file. In these cases, either a lineage
code on each element or a quality overlay (source data index, etc.)
shall be required.

The lineage portion shall also include reference to the specific control
information used. Control from the National Geodetic Reference System
shall be identified according to identifiers in that system, while other
points used for control shall be describe with sufficient detail to
allow recovery.

The lineage portion shall describe the mathematical transformations of
coordinates used in each step from the source material to the final
product. The locations of any registration points for coordinate
transformations shall be given. The methods used to make coordinate
transformations shall be documented. To fulfill this standard, it is
acceptable to make reference to separate documentation for the
coordinate transformation algorithm used, but the specific parameters
applied shall be described for the particular case. Documentation of a
transformation algorithm shall include the nature of computational steps
taken to avoid loss of digits through roundoff and shall include a set
of sample computations, including numerical values of coefficients, to
confirm equivalence of transformations. The documentation of a
transformation algorithm shall be available on request by a user
obtaining digital data even if that user is not licensed to use the
particular software.
