# ASCII File Structure

# [Content Standard for Digital Geospatial Metadata Part 1: Biological Data Profile]{style="font-style: italic; font-weight: normal;"}

Extension_Information:

Name: ASCII_File_Structure

Short_Name: asciistr

Type: compound

Rule: ASCII_File_Structure = 0{[Record
Delimiter](bp_Record_Delimiter.htm)}1 +

[Number_Header_Lines](bp_Number_Header_Lines.htm) +

([Description_of_Header_Content](bp_Description_of_Header_Content.htm))
+

[Orientation](bp_Orientation.htm) +

[Case_Sensitive](bp_Case_Sensitive.htm) +

0{[Authentication](bp_Authentication.htm)}1 +

0{[Quote Character](bp_Quote_Character.htm)}1 +

1{[Data Field](bp_Data_Field.htm)}n

Parent: Digital_Transfer_Information

Optionality: mandatory if applicable

Definition: Information about the content and format of an ASCII data
file.

Rationale: To provide the capability to completely and accurately
describe the content and format of an ASCII data file. This structure
was created with the goal of automatic machine processing of this
information for file transfer, data loading, and quality assurance.

Source: National Biological Information Infrastructure (NBII), USGS
Biological Resources Division, FGDC Biological Data Working Group

## Return to {#return-to style="margin-left: 21.60pt;
            margin-top: 14.00pt;
            margin-bottom: 0.00pt;"}

[Digital Transfer Information](bp_Digital_Transfer_Information.htm)
