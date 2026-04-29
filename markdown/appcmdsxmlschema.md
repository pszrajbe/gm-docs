## Application Commands XML Schema {#t158720 .heading2}

By default, custom commands created using the Command Wizard are
installed as application commands.  The Command Wizard creates an XML
file that is used to install the application command.  This section
describes the XML file and its use.

This section describes the XML schema for defining application commands.
For more information on application commands and configuring them for
add-on applications, refer to the Add On Desktop Configuration section.

The schema identifier information used to identify the XML schema
definition for GeoMedia is as follows:

  ---------------------- -------------------------------------------
  **Identifier**         **Value**
  Base schema name       appcmd
  Schema file name       gmappcmd.xsd
  Target namespace URI   http://www.intergraph.com/GeoMedia/appcmd
  Namespace prefix       gmappcmd
  ---------------------- -------------------------------------------

The XML schema definition references the following external schema
definition:

  ---------------------- ----------------------------------
  **Namespace Prefix**   **Target Namespace**
  xs                     http://www.w3.org/2001/XMLSchema
  ---------------------- ----------------------------------

### Header Information {#header-information .heading3}

The XML schema includes header information.

- XML version and encoding
- Target and reference namespaces
- Version information

**XML**\
**=version** 1.0\
  **=encoding** UTF-8

**xs:schema**\
**= targetNamespace** http://www.intergraph.com/GeoMedia/appcmd\
  **= elementFormDefault** qualified\
  **= attributeFormDefault** unqualified\
  **= xmlns:gmappcmd** http://www.intergraph.com/GeoMedia/appcmd\
  **= xmlns:xs** http://www.w3.org/2001/XMLSchema

  **xs:simpleType**\
    **= name** VersionType\
   **xs:restriction**\
      **= base** xs:string\
     **xs:enumeration**\
       **= value** 1.0

### Application Commands Schema Definition File {#application-commands-schema-definition-file .heading3}

The XML source code for the application commands\' schema definition
file is located in \<GeoMedia\>\\Schemas\\gmappcmd.xsd.

### Additional Information {#additional-information .heading3}

Additional information on delivering bitmap files for .NET commands is
located in Ribbon Bitmap.

### Examples {#examples .heading3}

See [Example XML Files](examples.htm "Example XML Files"){#h158723
.jumptemplate target="_self"} for example application command, menu, and
toolbar XML files that would be used together to add application
commands with menu and toolbar entries.
