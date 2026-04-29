# FeatureTreeviewServiceDotNet Object

### Description

The .NET component **FeatureTreeViewServiceDotNet** provides the same
interface as the **FeatureTreeviewService**, but works on the .NET
treeview control. The **FeatureTreeViewServiceDotNet** service populates
the .NET treeview control *System.Windows.Forms.TreeView*. It is
available under the Namespace *Intergraph.GeoMedia.GMService*. Although
the service provides the same interface as the existing
**FeatureTreeViewService**, there are the following differences in the
parameters and controls:

- This service requires that a .NET ImageList be associated with the
  treeview prior to passing it to the service.
- The **Populate** method of **FeatureTreeviewServiceDotNet** populates
  the .NET treeview control (*System.Windows.Forms.TreeView*).
- The syntax of the Populate method is as follows:
  - VB.NET - Populate (ByRef oControl As System.Windows.Forms.TreeView)
  - C# - Populate(ref System.Windows.Forms.TreeView oControl)
