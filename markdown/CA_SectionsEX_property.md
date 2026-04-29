# Sections Property

### Description

The **Sections** property specifies the inclusion or exclusion of the
FGDC Sections while copying information from an existing record to a new
record.

### Syntax

object.**Sections**

### Elements

**object**

Required. The **ExportCatalogRecordService** object.

### DataType

Read-Write Bitmask (Integer)

### Remarks

This property is required.

The default value is 127 so that all sections except userDefinedSection
are included. The following are the possible mask values. They can be
or-ed (\|) to select the sections. The constants specify whether or not
the associated section is to be included in the new record.

- *gmccSecIdentification* = 1 for the identification
- *gmccSecDataQuality* = 2 for the DataQuality section
- *gmccSecDataOrganization* = 4 for the DataOrganization section
- *gmccSecSpatialReference* = 8 for the SpatialReference section
- *gmccSecEntityAttribute* = 16 for the EntityAttribute section
- *gmccSecDistribution* = 32 for Distribution section
- *gmccSecMetadataReference* = 64 for the MetadataReference section
- *gmccSecUserDefined* = 128 for the UserDefined section
