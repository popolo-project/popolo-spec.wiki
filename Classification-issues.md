The Organization ontology has a section on [organizational classification](organizational-classification). It proposes two strategies for classification: either create subclasses of [Organization](http://www.w3.org/TR/vocab-org/#org:Organization), or use the [`classification`](http://www.w3.org/TR/vocab-org/#org:classification) property. In terms of theory:

>If the classification is not intrinsic to the organization but simply some way to group organizations, for example as part of a directory, then `org:classification` should be used. If the classification is a reflection of the intrinsic nature of the organization and affects other properties then the sub-class approach should be used. For example, only charities have charity numbers so it would be better to represent a charity as a sub-class of `org:FormalOrganization` rather than via a taxonomic labelling.

## Subclasses

The Organization ontology provides (among others) a class [OrganizationalUnit](http://www.w3.org/TR/vocab-org/#org:OrganizationalUnit), which is an organization that only has full recognition in the context of a larger organization. An organizational unit is not a legal person in its own right.

Subclasses should only be used if the benefits outweigh the additional complexity. It is of no use to create the classes `Partnership`, `LimitedCompany`, `UnlimitedCompany`, etc. if in your application all these classes behave the exact same way. It is simpler to use the `classification` property in that case.