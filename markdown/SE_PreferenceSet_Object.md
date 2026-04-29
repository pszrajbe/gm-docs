# PreferenceSet Object

### Description

The **PreferenceSet** object is a collection of stored preferences (such
as a connection name, a background color, and so forth). Preferences are
added, deleted, returned, and modified through methods on this object.
Preferences added to the collection can be stored as session or user
preferences. A session preference is available during a single work
session, a user preference is available in subsequent work sessions.

Methods for the **PreferenceSet** object provide the following
capabilities:

- Create a new preference and store it as a user or session preference.
- Delete an existing preference.
- Retrieve an existing preference.
- Modify an existing preference.

Properties for the **PreferenceSet** object specify the registry path
where a user preference is stored. Lastly, this object also fires a
**Change** event when a preference is created, deleted, or modified.

### Remarks

If you need to set the location of the default color palette, you can do
one of the following:

\- Copy the color palette file (for example, *Intergraph\\GeoMedia
Professional\\ColorPalettes\\DefaultColorPalette.xml*) into the *My
Documents* folder.

-OR-

\- Set the value of the *ColorPaletteFileName* preference set setting to
the full path and name of the color palette file that you want to use.
The registry key path is
HKEY_CURRENT_USER\\Software\\Intergraph\\Applications\\GeoMedia
Professional\\14.00\\PreferenceSet\\ColorPaletteFilename.

**Notes:**

- The value of the preference set setting must be in English because
  these settings are not translated.
- If you are using a GeoMedia product other than GeoMedia Professional,
  substitute *GeoMedia Professional* with the name of your product.
