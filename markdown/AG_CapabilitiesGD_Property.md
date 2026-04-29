# Capabilities Property

### Description

The **Capabilities** property is used to determine if the dataset object
can be used in certain operations. The basic item types are geocoding
and reverse geocoding.

### Syntax

object.**Capabilities**

### Elements

**object**

Required. The **GeocodingDataset** object.

### DataType

Read-Only Integer

### Remarks

The following list of constants specifies all the operations available
in the dataset:

- *gmgcGeocoding* - 1
- *gmgcReverseGeocoding* - 2

These can be or-ed to determine if one or more of the operations are
supported by the dataset.
