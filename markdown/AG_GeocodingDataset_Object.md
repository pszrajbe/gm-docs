# GeocodingDataset Object

### Description

The **GeocodingDataset** object has properties to allow for one or more
implementations of a geocoding interface, and to connect to the relevant
datasource as required by that implementation. The implementation of the
interface is based upon the high-performance AGI file. Multiple datasets
can all be referenced using a single lookup file or directory
(GeocodingDirectory) on disk.

The contents of the GeocodingDirectory, in relation to the datasets
contained within, are contained in an XML configuration file. This file
shall conform to the GeocodingDirectory XML Schema.

The **GeocodingDataset** object is not creatable directly, but is
created by **The GeocodingDirectoryService** object.
