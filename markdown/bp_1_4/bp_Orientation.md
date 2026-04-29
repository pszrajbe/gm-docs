# Orientation

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension_Information:

Name: Orientation

Short_Name: orienta

Type: text

Domain: "columnmajor" "rowmajor"

Parent: ASCII_File_Structure

Optionality: mandatory

Definition: Definition of the direction of information content as
represented in the ASCII file. Typical data sets are represented in
column major format, where each attribute in the data set is represented
as a column and each observation is a row. In contrast, row major data
sets represent attributes as rows and observations as columns. For
example, if one has 3 observations (1,2,3) of two attributes (A,B), in
column major format the first record of the datafile would contain the
first observation for both attributes (values A1,B1), but in row major
format the first record would contain all of the observations for only
attribute A (values A1,A2,A3).

Rationale: To provide accurate machine processable information for
transfer of ASCII files.

Source: National Biological Information Infrastructure (NBII), USGS
Biological Resources Division, FGDC Biological Data Working Group

## Return to {#return-to style="margin-left: 21.60pt;
            margin-top: 14.00pt;
            margin-bottom: 0.00pt;"}

[ASCII File Structure](bp_ASCII_File_Structure.htm)
