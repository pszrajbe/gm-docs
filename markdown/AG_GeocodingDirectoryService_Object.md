# GeocodingDirectoryService Object

### Description

The **GeocodingDirectoryService** is an object that allows client
software to easily obtain information about the geocoding datasets
contained in the directory, along with address format definitions.

A **GeocodingDirectory** is an *XML* file that contains meta information
about one or more geocoding datasets. For the GeoMedia implementation of
the **GeocodingEngine** (**GeoMedia.AGIGeocodingEngine**), these
datasets each consist of a single, portable file known as an *AGI* file.

The *GeocodingDirectory* file conforms to the **GeocodingDirectory** XML
Schema. The **GeocodingDirectoryService** is responsible for creating
the **GeocodingDataset** objects using the information in the *XML*
configuration file.

Another function of the **GeocodingDirectoryService** is to serve up
address transformations. Being able to determine the correct
transformation to use based on a combination of an input address format
and a geocoding dataset is part of this functionality.
