Any additional fields are candidates for new properties in Popolo. All differences must be addressed.

[Billy](https://github.com/sunlightlabs/billy) stores offices on people. However, this contact information would usually be related to their position in an organization. For example, Billy would usually store their work address, not their home address. It may therefore be preferable to store contact details on memberships (or, even better, posts).

* [List of all Billy schemas](https://github.com/sunlightlabs/billy/tree/master/billy/schemas)

## Person

* [Billy schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/person.json)
* [Billy API schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/api/legislator.json)

### Common fields

* `email`

### Additional fields

* Addresses
  * `offices`
  * `office_phone`
  * `office_address`
* Relations
  * `active`
  * `roles`
  * `old_roles`
  * `state`
  * `chamber`
  * `district`
  * `party`
* Identifiers
  * `votesmart_id`
  * `nimsp_candidate_id`
* Metadata
  * `created_at`
  * `updated_at`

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
* Scrapers sometimes set `+title`, which should be `honorific_prefix`
* Scrapers sometimes set `+facebook_url`, which should be under `links`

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
* `committee` or `subcommittee` instead of `name`
* `type` instead of `classification`

### Recommendations

#### Parties should be their own documents

In Billy, you may only say which party elected officials belong to. If Billy wants to support additional features relating to parties, they should be made into their own documents in an `organizations` or `popolo_organizations` collection.

#### Chambers should be their own documents

Billy should remove its assumption that jurisdictions have upper and lower chambers. (DC has neither, for example). While removing this assumption, each chamber should be made into its own document in an `organizations` or `popolo_organizations` collection, and not embedded in `metadata` documents. Committees can be related to chambers and to one another through the `parent_id` field.

According to the [W3C organization ontology](http://www.w3.org/TR/vocab-org/#organizational-classification), it is recommended for chambers to be distinguished from committees by each subclassing an organization class, instead of using a `classification` field. In many ORMs, a `_type` field tracks a document's class.

## Membership

Roles are stored on the `roles` and `old_roles` fields of people, and on the `members` field of committees. A membership is serialized as an embedded document, so one of the two parties to the membership need not be represented on the embedded document.

### Common fields

From legislators:

  * `role`
  * `start_date`
  * `end_date`

From committees:

  * `role`

### Additional fields

From legislators:

  * `term`
  * `district`
  * `party`
  * `other_parties`
  * `position`

From committees:

  * `leg_id`

### Differences

From legislators:

  * `state`, `chamber`, `committee` and/or `subcommittee` instead of `organization_id`

From committees:

  * `name` or `legislator` instead of `person_id`

* Scrapers sometimes set `sworn_in_date`, which should be the `start_date` on a membership

## Address

### Common fields

* `type`
* `address`
* `fax`

### Additional fields

* `name`
* `email`

### Differences

* `phone` instead of `voice`

## General recommendations

### Posts should be their own documents

Billy's `districts` collection conflates district names and post names. In OpenStates, for [DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv), there are two city-wide districts named "At-Large" and "Chairman". In Popolo, this would be more correctly modeled as one area to which multiple posts are related: one "Chairman" and four "Councilmember At-Large" posts. Making posts their own documents would solve this issue, and also make it easier to know if post is vacant.

*FYI: A district name in OpenStates can be an integer, a single capital letter ([AK](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/ak.csv)), an integer followed by a single capital letter ([MN](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/mn.csv)), a roman numeral ([PR](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/pr.csv)), a name with an optional number ([NH](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/nh.csv), [VT](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/vt.csv)), "At-Large" or "Chairman" ([DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv)).*