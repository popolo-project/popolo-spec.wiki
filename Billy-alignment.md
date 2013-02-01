Any additional fields are candidates for new properties in Popolo. All differences must be addressed.

[Billy](https://github.com/sunlightlabs/billy) stores offices on people. However, this contact information would usually be related to their position in an organization. For example, Billy would usually store their work address, not their home address. It may therefore be preferable to store contact details on memberships (or, even better, posts).

* [List of all Billy schemas](https://github.com/sunlightlabs/billy/tree/master/billy/schemas)

## Person

* [Billy schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/person.json)
* [Billy API schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/api/legislator.json)

### Common fields

* `email`

### Additional fields

* `offices`
* `office_phone`
* `office_address`

### Differences

* Its MongoDB collection is `legislators` not `people` or `popolo_people`. This change should be made anyhow to reflect the fact that non-legislators sometimes appear in this collection, e.g. city mayors.
* `full_name` instead of `name`
* `first_name` instead of `given_name`
* `middle_name` instead of `additional_name`
* `last_name` instead of `family_name`
* `suffixes` instead of `honorific_suffix`
* `photo_url` instead of `image`
* `sources` instead of `links`
* `url` is top-level instead of under `links`
* `gender` should be a core field not a `+` field
* Billy should not set a `_type` field unless it is necessary

## Organization

Billy supports a fixed hierarchy of legislature, chambers and committees. However, only committees have MongoDB documents; legislatures and chambers are defined in [metadata documents](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/metadata.json).

* [Billy schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/committee.json)
* [Billy API schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/api/committee.json)

### Additional fields

* `members`
* `sources`

### Differences

* Its MongoDB collection is `committees` not `organizations` or `popolo_organizations`
* It implements organizational hierarchy by storing the parent organizations on `state`, `chamber` and `committee` fields. It uses `parent_id` only for the relationship between committees and subcommittees.
* One of `committee` or `subcommittee` instead of `name`
* `type` instead of `classification`

## Membership

[go over `roles`]

## Address

[go over `offices`]

## Parties should be their own documents

In Billy, you may only say which party elected officials belong to. If Billy wants to support additional features relating to parties, they should be made into their own documents. To be maximally compatible with Popolo, they should appear in the `organizations` collection described below.

## Chambers should be their own documents

Billy should remove its assumption that jurisdictions have upper and lower chambers. While removing this assumption, each chamber should be made into its own document, and not embedded in `metadata` documents.

To be maximally compatible with Popolo, the `committees` collection should be renamed to `organizations`, and both committee and chamber documents should appear in this collection.

Committees can be related to chambers and to one another through a `parent_id` field. A `parent_ids` field can optionally be implemented to list all the parents of a document.

According to the [W3C organization ontology](http://www.w3.org/TR/vocab-org/#organizational-classification), chambers should be distinguished from committees by each subclassing an organization class, instead of using a `classification` field. In many ORMs, a `_type` field tracks a document's class.

## Posts should be their own documents

Billy's `districts` collection conflates district names and post names. In OpenStates, for [DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv), there are two city-wide districts named "At-Large" and "Chairman". In Popolo, this would be more correctly modeled as one district to which multiple posts are related: one "Chairman" and four "Councilmember At-Large" posts. Making posts their own documents would solve this issue, and also make it easier to know if post is vacant.

*FYI: A district name in OpenStates can be an integer, a single capital letter ([AK](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/ak.csv)), an integer followed by a single capital letter ([MN](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/mn.csv)), a roman numeral ([PR](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/pr.csv)), a name with an optional number ([NH](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/nh.csv), [VT](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/vt.csv)), "At-Large" or "Chairman" ([DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv)).*

## Rename collections

* Rename `districts` to `areas` or `popolo_areas`