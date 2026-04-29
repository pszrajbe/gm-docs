# Geologic Age

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension_Information:

Name: Geologic_Age

Short_Name: geolage

Parent: Single_Date/Time

Parent: Beginning_Geologic_Age

Parent: Ending_Geologic_Age

Type: Compound

Rule: Geologic_Age = [Geologic_Time_Scale](bp_Geologic_Time_Scale.htm) +

[Geologic_Age_Estimate](bp_Geologic_Age_Estimate.htm) +

0{[Geologic Age Uncertainty](bp_Geologic_Age_Uncertainty.htm)}1 +

0{[Geologic Age Explanation](bp_Geologic_Age_Explanation.htm)}1 +

(1{[Geologic Citation](bp_Geologic_Citation.htm)}n)

Definition: A name, code, or date describing an event or period in
geologic time, expressed either as an absolute date calculated using a
named dating method, or as a relative date that is drawn from
stratigraphy or biostratigraphy.

Rationale: To provide the capability to describe the geologic dates
relevant to a data set. Calendar dates as provided in the ISO 8601
dating system used in the standard CSDGM are not adequate to describe
geologic time periods. Absolute geologic time is usually measured in
"millions of years" before present, but may use different units and
relative base times. Relative geologic time is measured by subdivisions
of the earth's geology in an order based upon relative age, most
commonly, vertical or stratigraphic position. The actual dating systems
used in geologic studies often tie relative times measured through
stratigraphy or biostratigraphy to a particular absolute time using
radioisotope dating techniques, among others. As these methods for
absolute dating have improved, the estimates of the dates for strata
have changed, consequently, it would be inaccurate to record absolute
dates in situations where relative dates were measured. This structure
is provided as an optional alternative to the standard calendar dates
provided by ISO 8601.

Source: U.S. Geological Survey, FGDC Biological Data Working Group,
National Biological Information Infrastructure (NBII)

## Return to {#return-to style="margin-left: 21.60pt;
            margin-top: 14.00pt;
            margin-bottom: 0.00pt;"}

[Single Date/Time](../Md_time/md_9_1.htm)[
]{style="x-text-underline: normal; /*begin!kadov{{*/ text-decoration: underline; /*}}end!kadov*/ "}

[Beginning Geologic Age](bp_Beginning_Geologic_Age.htm)[
]{style="x-text-underline: normal; /*begin!kadov{{*/ text-decoration: underline; /*}}end!kadov*/ "}

[Ending Geologic Age](bp_Ending_Geologic_Age.htm)
