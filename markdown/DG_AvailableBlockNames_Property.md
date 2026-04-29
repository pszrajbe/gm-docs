# AvailableBlockNames Property

### Description

The **AvailableBlockNames** property returns the list of all of the
available block names from the specified block drawing file and the
output file (in append mode), so that you can select from this list to
specify the **BlockName** property. It also lists a special block name
called *DWGFilename*, which identifies the entire block drawing file. If
the block drawing file already contains a block with the name
*DWGFilename*, then the block name listed refers to the block within the
file and not the entire drawing file. Note that if the *DWGFilename*
exceeds a length of 26 characters, it is truncated to 26 characters. All
of the special characters within the *DWGFilename* that are not allowed
for a block name (such as the space character \' \') are replaced with
an underscore character \'\_\'. If a block name appears in both the
specified block drawing file and the output file, the block name is
listed only once and refers to the block in the output file.

### Syntax

object.**AvailableBlockNames**

### Elements

**object**

Required. The **ExportToAutoCADService** object.

### DataType

Read-Only Variant (VT_ARRAY \| VT_BSTR)

### Remarks

The default value is Empty.
