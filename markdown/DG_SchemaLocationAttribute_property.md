# SchemaLocationAttribute Property

### Description

The **SchemaLocationAttribute** property is the reference to the schema
file that is embedded within the exported GML data. If set, the string
specified in this property is the value of the *schemaLocation*
attribute.

### Syntax

object.**SchemaLocationAttribute**

### Elements

**object**

Required. The **ExportToGMLService** object.

### DataType

Read-Write String

### Remarks

This is an optional property.

The *schemaLocation* attribute is an attribute at the root element of
every GML file. This attribute contains the URI of the Schema file
against which the GML file will be validated. The output of the
*schemaLocation* attribute and its value by **ExportToGMLService**
depends upon the following conditions:

- If the **SchemaLocationAttribute** property is set, the value
  specified in this property will be output as the value of the
  *schemaLocation* attribute, regardless of whether or not the
  **OutputSchemaTarget** property is set.
- If the **SchemaLocationAttribute** property is not set, and:
  - If the **OutputSchemaTarget** property is set to output to a file,
    the value specified in the **OutputSchemaTarget** property will be
    output as the location of the schema file in the *schemaLocation*
    attribute; that is, the *schemaLocation* attribute will have the
    value set as \"http://www.intergraph.com/geomedia/gml
    \<**OutputSchemaTarget** property value\>\".
  - If the **OutputSchemaTarget** property is set to output to any
    custom object that supports persistence other than a file, the
    *schemaLocation* attribute will not be output in the GML file.
  - If the **OutputSchemaTarget** property is not set, the
    *schemaLocation* attribute will not be output in the GML file.
