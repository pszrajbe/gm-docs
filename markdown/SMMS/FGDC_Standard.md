### FGDC Standard

FGDC stands for Federal Geographic Data Committee. This is the U.S.
federal committee responsible for creating and maintaining the most
widely adopted standard for metadata currently in use\--the FGDC
[Content Standards for Digital Geospatial
Metadata]{style="font-style: italic;"}, commonly called the FGDC
standard.

The FGDC standard is like a style guide for metadata. It defines what
information belongs in a metadata record and the order in which it is
presented.

The purpose of the FGDC standard is to provide a common definition for
metadata for everyone in the GIS community to follow. Through use of a
common standard, it becomes easier for those within and among different
organizations to access data through metadata.

The FGDC standard divides a metadata record into seven main sections:

- [Identification Information:]{style="font-weight: bold;"} Basic
  information about the feature class. Where did the data originate? How
  current is it? For what purpose was it created? What geographic area
  does it cover?

- [Data Quality Information:]{style="font-weight: bold;"} A data quality
  assessment. How accurate is the data? What steps were followed in the
  creation of the data? What, if any, source maps were used to create
  the data?

- [Spatial Data Organization Information:
  ]{style="font-weight: bold;"}How is spatial data represented in the
  feature class? What objects were used to represent space\--point?
  vector? raster?

- [Spatial Reference Information:]{style="font-weight: bold;"}The
  description of the reference frame for, and the means to encode,
  coordinates in the dataset\--e.g., how is the data projected?

- [Entity and Attribute Information:]{style="font-weight: bold;"} A
  description of the content of the feature class, including entity
  types (e.g., \"road\") and their attributes (e.g., \"heavy duty,\"
  \"light duty,\" or \"trail.\")

- [Distribution Information:]{style="font-weight: bold;"} The process
  for obtaining the feature class. From whom may it be obtained? In what
  media is it available? How large is the dataset? Can it be downloaded?
  Does it cost anything?

- [Metadata Reference Information:]{style="font-weight: bold;"}
  Information about the metadata. When was the metadata record created?
  Who is the responsible party? When was it last updated? What standard
  (e.g., the FGDC standard) was followed to create the metadata?

Additionally, there are three "supporting" sections, named so because
the information in these sections is never stand-alone, but, rather is
integrated into the seven main sections.

- [Citation Information:]{style="font-weight: bold;"} The recommended
  reference to be used for the dataset, e.g., when citing the dataset as
  a source.

- [Time Period Information:]{style="font-weight: bold;"} Information
  about the data and time of an event, e.g., how current is the dataset?

- [Contact Information:]{style="font-weight: bold;"} Information
  regarding the persons or organizations associated with a dataset,
  e.g., who created the dataset? Who do I contact to obtain the data?

Each section contains individual metadata elements or metadata fields.
The FGDC standard divides these elements into three categories:
mandatory, mandatory if applicable, and optional. A metadata record that
contains all the mandatory elements is said to be FGDC-compliant.

Under the FGDC standard, there is a one-to-relationship between a
metadata record and the map layer (feature class). In other words, you
should have one metadata record per feature class.
