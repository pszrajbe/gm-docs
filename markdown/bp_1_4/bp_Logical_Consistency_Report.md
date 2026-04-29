# Logical Consistency Report

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Section: 2.2

Name: Logical Consistency Report

Definition: an explanation of the fidelity of the relationships in the
data set and the tests used.

Status: Mandatory

Type: Text

Domain: free text

Extended Domain: \'not applicable\'

Short Name: logic

FAQ: / Notes:

Q: What does SDTS say about logical consistency?

A: A report on logical consistency shall describe the fidelity of
relationships encoded in the data structure of the digital spatial data.
The report shall detail the tests performed and the results of the
tests.

[Test of Valid Values:]{style="font-style: italic;"} Tests for
permissible values may be applied to any data structure. Such a test can
detect gross blunders, but it does not ensure all aspects of logical
consistency.

[General Tests for Graphic Data:]{style="font-style: italic;"} A data
base containing lines may be subjected to the following general
questions: Do lines intersect only where intended?; Are any lines
entered twice?; Are all areas completely described?; Are there any
overshoots or undershoots?; Are any polygons too small, or any lines too
close? Different tests may be applied to address these questions, but
the quality report shall contain a description of the tests applied or
reference to documentation of the software used. The report shall state
whether all inconsistencies were corrected or it shall detail the
remaining errors by case.

[Specific Topological Tests:]{style="font-style: italic;"} For
exhaustive area coverage data transmitted as chains or derived from
chains, it is permissible to report logical consistence as
'Topologically Clean' under the condition that an automated procedure
has verified the following conditions: a) All chains intersect at nodes.
Use of exact case or tolerance shall be reported. b) Cycles of chains
and nodes are consistent around polygons. Or, alternatively, cycles of
chains and polygons are consistent around nodes. c) Inner rings embed
consistently in enclosing polygons.

The quality report shall identify the software (name and version) used
to verify these conditions.

[Date of Test:]{style="font-style: italic;"} The report shall include
the date on which the tests were applied. If corrections and
modifications have occurred after the test for logical consistency, the
quality report shall indicate how the new information was checked for
logical consistency.

Return to

[Data Quality](../Md_dq/md_2_0.htm)
