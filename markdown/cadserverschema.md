#### CAD Server Schema {#t121471 .heading4}

The CAD Server schema provides the definition of the feature classes for
the CAD GDO server. The Define CAD Server Schema File utility is used to
assist you in defining your feature classes. This task requires that you
define the parameters needed by the Define CAD Server Schema File
utility. You define your feature classes based on the different types of
attributes that a graphic element may contain. This schema definition is
stored in a Microsoft Access database.  The Define CAD Server Schema
File utility uses the template files delivered with the product to
assist you in defining your feature classes. The following three
templates are delivered with the product for MicroStation (IGDS),
MicroStation Version 8, and AutoCAD:

- *MstnTemplate.csd*
- *MstnV8Template.csd*
- *AutoCadTemplate.csd*

The schema provides the following:

- Describes the storage for feature class definitions.
- Defines the storage of a graphic index.
- Defines the storage for the metadata of the element's attributes
  (non-database attributes). This encompasses all attributes, even those
  that do not participate in the definition of a feature.
- Allows server builders to add more attribute metadata and more feature
  definitions.
- Does not allow feature definition to be based on the attributes of a
  database table.
- Is the same for all CAD servers.

If an attribute table exists for a feature class, all the elements of
that feature class may or may not contain a linkage to that table.

In order to reduce the complexity of the schema, the following
assumptions are made:

- The primary unique key for a graphic-only feature class (that is, no
  database linkage) consists of one attribute, and it is the same for
  all graphic-only feature classes defined in the schema.  The schema
  defines the key. **ID** is the default primary unique key defined for
  the graphic-only feature classes.
- The primary unique key for a feature class that has a database
  attribute table consists of one attribute, and it is the same for all
  feature classes that have attribute tables. The schema defines the
  key. In the MicroStation (IGDS) template file, **mslink** is the
  default primary unique key for any feature class with database
  linkages. In the MicroStation Version 8 and AutoCAD template files,
  **ID** is the default primary unique key for any feature class with
  database linkages.

+-----------------------------------------------------------------------+
| ### See Also {#see-also .relatedheading}                              |
|                                                                       |
| [Appendix](121470.htm){target="_self"}                                |
|                                                                       |
| [AutoCAD Scanner](autocadscanner.htm){target="_self"}                 |
|                                                                       |
| [IGDS Scanner](igdsscanner.htm){target="_self"}                       |
|                                                                       |
| [MicroStation Version 8                                               |
| Scanner](microstationversion8scanner.htm){target="_self"}             |
|                                                                       |
| [Error Handling](errorhandling.htm){target="_self"}                   |
|                                                                       |
| [Rich Text Format (RTF) Specification](rtfspec.htm){target="_self"}   |
+-----------------------------------------------------------------------+
