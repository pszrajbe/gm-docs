# GFeatureModel Object

The Feature model represents one connection to a GeoMedia warehouse.
This warehouse contains metadata information that defines an abstract
view on the underlying data tables. The AFM metadata storage can be
thought of as a dictionary that translates the view of data from its
physical form as stored in a GDO warehouse to a purely logical form
represented by a set of feature classes. Several dictionaries can be
used to translate the same physical data to different logical
interpretations. One AFM metadata storage can address data in a single
GDO data warehouse.

![](PW_00000000.gif){border="0" vspace="0" hspace="0"}

### Supported Interfaces

The **GFeatureModel** object supports the following interfaces:

- [**GFeatureModel Interface**](PW_GFeatureModel_Object.htm)

- [**GPersist Interface**](PW_GPersist_Object.htm)

### Persistable Properties

The following table describes the persistable properties of the
**GFeatureModel** object. The properties are exposed through the
**GPersist** interface using the **GPersistData** object and through the
**GPersist** interface using the **PropertyDefinitions** property.

  -------------------- --------------------- -------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Property Name**    **Data Type**         **Required**   **Comments**
  gmfmDbExclusive¹     vbBoolean             No             Sets or returns a boolean containing the mode to open the database (exclusive access or not). The default value is False.
  gmfmDbModTrack       vbBoolean             No             Sets or returns a boolean containing a value that indicates whether or not it should handle modification tracking. The default value is True.
  gmfmDbName           vbString              See comments   Sets or returns a string which is the name of the database. The database property that this corresponds to is the **Name** property, and the connection object's property that this corresponds to is the **Location** property. The property is optional if the gmfmDbType property is not set, but is required if it is set.
  gmfmDbReadOnly       vbBoolean             No             Sets or returns a boolean containing a value that indicates whether the database should be opened in read-only or in read/write mode. The default value is False.
  gmfmDbSource         vbString              No             Sets or returns a string that has additional connection information. The database property to which this corresponds is the **Connect** property, and the connection object's property to which this corresponds is the **ConnectInfo** property.
  gmfmDbType           vbString              No             Sets or returns the ProgID of the database to create. This property is used to determine if there is an external database, and the other gmfmDb\* properties are ignored if this property is not set.
  gmfmFeatureClasses   vbArray \| vbObject   No             Sets or returns an array of **GFeatureClass** objects.
  -------------------- --------------------- -------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

¹ The Db properties for the feature model are only populated when the
metadata warehouse is different from the data warehouse. There is an
additional property that is persisted when the Db properties are
populated. The additional property is DbExtendedInfo. The purpose of the
property is dependent on the Store Password registry setting for the
underlying data server. If this property is True, nothing is stored in
the DbExtendedInfo field and the password is stored as a part of the
DbSource string. If this property is False, the password is extracted
from the DbSource string and stored in the DbExtendedInfo property as a
long binary.
