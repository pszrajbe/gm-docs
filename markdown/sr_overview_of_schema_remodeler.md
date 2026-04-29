## Overview of the Schema Remodeler Utility {#t342864 .heading2}

![exclamation_point_icon](769380.png){#f769380 .embeddedgiffiletemplate
height="32" width="32" vspace="0" hspace="0" align="bottom" border="0"}
This utility is available only in the GeoMedia Professional tier.

Schema Remodeler is a standalone utility that facilitates the migration
of data from one format to another.  It can be invoked from both a
graphical user interface and the command prompt. With Schema Remodeler,
data can be read from one or more Geographic Data Objects (GDO)
supported formats, transformed, and written to any read-write GDO
supported format or supported export format.

Schema Remodeler stores and retrieves the user defined mappings and
transformations in a specified Transformation Warehouse.  The
Transformation Warehouse is an Access database with a *.dwt* extension.
 This extension is a registered extension associated with the Schema
Remodeler Utility.  Double clicking on a file with the *.dwt* extension
automatically opens the Schema Remodeler Utility.

![](o342956.png){#f342956 .hgdalloutputslinkedgeomediatemplate
height="244" width="623" vspace="0" hspace="0" align="bottom"
border="0"}

Supported GDO Formats

Schema Remodeler utilizes GDO technology to read spatial data from any
GeoMedia Professional supported read-only or read-write warehouse, and
to write spatial data to any GeoMedia Professional supported read-write
warehouse.

Supported Export File Formats

Schema Remodeler utilizes GeoMedia\'s export capabilities to output data
to various export file formats. The supported export data formats are:

- Oracle Object Model
- SQL Server
- MicroStation 7 (default setting)
- MapInfo Interchange Format
- ArcView Shape File
- MicroStation 8
- AutoCAD

Feature Class Mapping

Feature classes from one or more data sources (the *source*
connection(s)) are mapped to feature classes in another data source (the
*target* connection), by defining *feature sets*.  Feature class names
do not have to match.  When you execute Schema Remodeler, either from
the dialog box or from the command line, the data is then migrated from
the source to the target warehouse. In addition, before execution, you
can also select one or more *transformations* for the source feature
classes to undergo before they are migrated to the target warehouse.

Transformation Capabilities

The transformation engine utilizes transformation pipes to manipulate or
filter data before outputting to the target.  Schema Remodeler performs
coordinate system transformations intrinsically.  A description of
supported transformations is included in the table below.

  ------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Transformation**                                **Description**
  Spatial Filtering                                 A spatial area along with a spatial operator can be specified.  Once defined, only features that relate to the spatial area, as defined by the spatial operator, will be transformed.  The spatial filter is applied to the originating pipe.  Supported spatial operators are: *Contained By* (*gdbEntirelyContainedBy*), *Entirely Inside* (*gdbEntirelyContains*), *Overlap* (*gdbTouches*), and *Does Not Overlap* (*gdbNotTouches*).  *Touch* refers to any part of the defined area touching the feature (not just the area boundary).
  Attribute Filtering                               The source feature class can be filtered based on one or more specific attributes. For example, if only the Missouri river was to be transformed (from the USSampleData set), the following attribute filter would be applied:  River_Name = \"Missouri\"
  Temporal Filtering                                Temporal filtering of data can be done on any feature that supports start and end date columns, such as the GeoMedia Desktop transaction management data formats. Filtering can be done to select only changed records, to select a snapshot, or to select a snapshot with retired records.
  Analytical Merge                                  Analytical Merge gives the ability to dynamically merge features from a single feature class as well as aggregate attributes for those features into a single output feature.
  Spatial Intersection                              Spatial Intersection gives the ability to intersect features from two feature classes, returning the geometry representing their intersection.  Clipping can be accomplished using the Spatial Intersection transformation by ensuring one of the feature sets is the clipping boundary.
  Spatial Difference                                Spatial Difference gives the ability to intersect features from two feature classes, returning the geometry representing their difference (non-intersecting portions)
  Spatial Query                                     Spatial Query gives the ability to filter geometries of features from one feature class based on its spatial relationship with features from another feature class.
  Functional Attributes                             GeoMedia Professional\'s powerful functional attributes capability is provided as a way to transform data. Functional attributes support a number of different expressions for manipulating both spatial and non-spatial data. Refer to the online help for more information on Functional Attributes.
  Sequenced Values                                  Many primary key columns are a numeric sequence of values. These values often have no business meaning. The Sequence transformation allows for insertion of sequential numeric values.
  Transformation of data using custom logic (API)   Transformation of data using custom logic provides the ability to insert user-defined logic during the transformation process. The logic is compiled into an ActiveX dll, and used by Schema Remodeler.  This is a public interface.
  ------------------------------------------------- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
