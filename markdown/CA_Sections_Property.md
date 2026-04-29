# Sections Property

### Description

The **Sections** property specifies your choice about
inclusion/exclusion of the FGDC Sections while copying information from
an existing record to a new record.

### Syntax

object.**Sections**

### Elements

**object**

Required. The **CreateCatalogRecordService** object.

### DataType

Read-Write Bitmask (Integer)

### Remarks

Required to set the user\'s choice about the inclusion/exclusion of FGDC
sections in the new catalog record. The default value is set to 255 so
that all sections are included. This property is used only if
SourceTitle property is set.

The following are the mask values. They can be or-ed (\|) to select the
sections.

- *gmccSecIdentification* = 1 specifies whether or not the
  identification section is to be included in the new record
- *gmccSecDataQuality* = 2 specifies whether or not the DataQuality
  section is to be included in the new record
- *gmccSecDataOrganization* = 4 specifies whether or not the
  DataOrganization section is to be included in the new record
- *gmccSecSpatialReference* = 8 specifies whether or not the
  SpatialReference section is to be included in the new record
- *gmccSecEntityAttribute* = 16 specifies whether or not the
  EntityAttribute section is to be included in the new record
- *gmccSecDistribution* = 32 specifies whether or not the Distribution
  section is to be included in the new record
- *gmccSecMetadataReference* = 64 specifies whether or not the
  MetadataReference section is to be included in the new record
- *gmccSecUserDefined* = 128 specifies whether or not the UserDefined
  section is to be included in the new record
