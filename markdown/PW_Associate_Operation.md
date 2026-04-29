# Associate Operation

The Associate operation associates a feature to one or more other
features. This operation provides the following capabilities:

- Determines if a source feature has an association role defined with
  another (target) feature, and, if it does, associates the source
  feature to the target feature.
- Provides the ability to perform this behavior on a collection of
  target features; that is, associates a collection of target features
  to the source feature.

This operation can be customized by writing a custom event handler
object that responds to the events of the
[**CustomAssociateAdvisor**](PW_CustomAssociateAdvisor_Object.htm)
interface.
