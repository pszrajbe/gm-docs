##### FIELDLOOKUP {#t915455 .heading5}

The *FIELDLOOKUP* metadata table provides a unique identifier
(*INDEXID*) for every column in every table (feature class) in the
user's schema. These identifiers are then used by other metadata tables.
The definition of the table is:

![The Default GDOSYS Schema Definition (14) New](882347.png){#f882347
.embeddedpngfiletemplate height="81" width="382" vspace="0" hspace="0"
align="bottom" border="0"}

- *INDEXID* -- This field stores the unique identifier for every column
  in every table/view. The *INDEXID* is used as a reference by other
  metadata tables such as *ATTRIBUTEPROPERTIES* and
  *GEOMETRYPROPERTIES*. The value is generated from the GDOSYS sequence
  *FIELDLOOKUPINDEXID1*.
- *FEATURENAME* -- This field stores the table name in the format
  *OWNER.TABLE*. This format is required.
- FIELDNAME -- This field stores each of the column names that are in
  the associated field name.
