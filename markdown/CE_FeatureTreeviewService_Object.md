# FeatureTreeviewService Object

### Description

The **FeatureTreeviewService** provides an interface for populating the
standard Microsoft treeview and **GMDropDownTreeview** control with
various kinds of GeoWorkspace-resident GRecordsets such as those from
waewhouse connections / feature classes, queries, spatial models,
spatial filter reference features, and categories.

The following points summarize the functionality of this service:

- This service takes as input the standard Microsoft treeview control or
  the **GMDropDownTreeview** control, the GeoMedia **Application**
  object, and application-level or document-level information that
  determines the content of the treeview (Categories, Queries,
  Connections, and so forth, either individually or in combinations).\
- The service requires that the standard Microsoft *ImageList* control
  is associated with the treeview before passing it to the service.\
- The service will populate this *ImageList* with a list of images used
  in the treeview.\

### Remarks
