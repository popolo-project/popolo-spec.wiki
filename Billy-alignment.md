Any additional fields are candidates for new properties in Popolo. All differences must be addressed.

[Billy](https://github.com/sunlightlabs/billy) stores offices on people. However, this contact information would usually be related to their position in an organization. For example, Billy would usually store their work address, not their home address. It may therefore be preferable to store contact details on posts.

* [List of all Billy schemas](https://github.com/sunlightlabs/billy/tree/master/billy/schemas)

The following Billy fields were discovered using the [Variety](https://github.com/variety/variety) MongoDB schema analyzer.

## Person

* [Billy schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/person.json)
* [Billy API schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/api/legislator.json)

### Common fields

* `email`

### Additional fields

* Offices
  * `offices`
  * `+capitol_office`
  * `+district_offices`
  * `+office`
  * `+contact_form`
* Telephone numbers
  * `office_phone`, which seems to be equal to one of the office's `phone`
  * `+phone`
  * `+bis_phone`
  * `+business_phone`
  * `+capital_phone`
  * `+capitol_phone`
  * `+district_phone`
  * `+fax`
  * `+fax_number`
  * `+home_phone`
  * `+office_fax`
  * `+office_phone`
  * `+other_phone`
  * `+phone_number`
  * `+capitol_office.phone`
  * `+district_offices.phone`
* Addresses
  * `office_address`, which seems to be equal to one of the office's `address`
  * `+address`
  * `+capital_address`
  * `+capitol_address`
  * `+city`
  * `+county`
  * `+district_address`
  * `+full_address`
  * `+office_address`
  * `+office_loc`
  * `+room`
  * `+zip`
  * `+zipcode`
  * `+capitol_office.street`
  * `+capitol_office.zip`
  * `+capitol_office.city`
  * `+district_offices.street`
  * `+district_offices.zip`
  * `+district_offices.city`
* Relations
  * `active`
  * `roles`
  * `old_roles`
  * `country` (always `us`)
  * `level` (always `state`)
  * `state`
  * `chamber`
  * `district`
  * `party`
  * `+district`
  * `+disctict_name`
  * `+district_name`
  * `+party`
  * `+resident_county`
  * `+role`
  * `+start_year`
  * `+sworn_in_date`
  * `+town_represented`
  * `+end_date`
* Links
  * `sources.retrieved`
  * `sources.+page`
* Crosswalk identifiers
  * `nimsp_id`
  * `nimsp_candidate_id`
  * `transparencydata_id`
  * `votesmart_id`
  * `+oregon_member_id`
* Metadata
  * `created_at`
  * `updated_at`
* Miscellaneous
  * `notice`
  * `+leg_status`
  * `+legal_position`
  * `+notice`
* Internal?
  * `_all_ids`
  * `_code`
  * `_contributions_start_year`
  * `_total_contributions`
  * `_guid`
  * `_locked_fields`
  * `_scraped_name`

### Differences

* Its MongoDB collection is `legislators` not `people` or `popolo_people`. This change should be made anyhow to reflect the fact that non-legislators sometimes appear in this collection, e.g. city mayors.
* `full_name` instead of `name`
* `first_name` instead of `given_name`
* `middle_name` instead of `additional_name`
* `last_name` instead of `family_name`
* `+title` instead of `honorific_prefix`
* `suffixes`, `suffix` or `+suffix` instead of `honorific_suffix`
* `nickname` instead of `other_names`
* `+gender` instead of `gender`
* `+email` or `+email_address` instead of `email`
* `occupation`, `+occupation` or `+profession` instead of `summary`
* `+biography` instead of `biography`
* `photo_url`, `+photo`, `+image_url` or `+img_url` instead of `image`
* `sources` instead of `links`
* `url`, `+additional_info_url`, `+facebook_url`, `+leg_url`, `+url` and `+website` are top-level instead of under `links`
* Billy should not set a `_type` field unless it is necessary

## Organization

Billy supports a fixed hierarchy of legislature, chambers and committees. However, only committees have MongoDB documents; legislatures and chambers are defined in [metadata documents](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/metadata.json).

* [Billy schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/committee.json)
* [Billy API schema](https://github.com/sunlightlabs/billy/blob/master/billy/schemas/api/committee.json)

### Additional fields

* `members`
* `sources`
* `+description`
* `+meetings_info`
* `+session`
* `+status`
* Contact information
  * `comm_type`
  * `contact_info`
  * `+comm_type`
  * `+contact_info`
  * `+office_hours`
  * `+office_phone`
* Personnel
  * `aide`
  * `+aide`
  * `+secretary`
* Identifiers
  * `votesmart_id`
  * `+az_committee_id`
* Codes
  * `+action_code`
  * `+code`
* Internal?
  * `_all_ids`
  * `_code`
  * `_guid`

### Differences

* Its MongoDB collection is `committees` not `organizations` or `popolo_organizations`
* It implements organizational hierarchy by storing the parent organizations on `country`, `level`, `state`, `chamber` and `committee` fields. It uses `parent_id` only for the relationship between committees and subcommittees.
* `committee` or `subcommittee` instead of `name`
* `+short_name` instead of `other_names`
* `type` or `+type` instead of `classification`
* Billy should not set a `_type` field unless it is necessary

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

  * `start_date`
  * `end_date`

From committees:

  * `role`

### Additional fields

From legislators:

* `country` (always `us`)
* `level` (always `state`)
* `state`
* `chamber`
* `district`
* `committee`
* `subcommittee`
* `committee_id`
* `term`
* `party`
* `other_parties`
* `position`
* `+active`
* `+legislator`

From committees:

* `leg_id`
* `_code`
* `_guid`
* `+chamber`

### Differences

From legislators:

* `state`, `chamber`, `committee` and/or `subcommittee` instead of `organization_id`
* `type` instead of `role`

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
* `+url`

### Differences

* `phone`, `+office_phone`, `+home_phone` instead of `voice`
* `+cellphone` instead of `cell`

## General recommendations

### Posts should be their own documents

Billy's `districts` collection conflates district names and post names. In OpenStates, for [DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv), there are two city-wide districts named "At-Large" and "Chairman". In Popolo, this would be more correctly modeled as one area to which multiple posts are related: one "Chairman" and four "Councilmember At-Large" posts. Making posts their own documents would solve this issue, and also make it easier to know if post is vacant.

*FYI: A district name in OpenStates can be an integer, a single capital letter ([AK](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/ak.csv)), an integer followed by a single capital letter ([MN](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/mn.csv)), a roman numeral ([PR](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/pr.csv)), a name with an optional number ([NH](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/nh.csv), [VT](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/vt.csv)), "At-Large" or "Chairman" ([DC](https://github.com/sunlightlabs/openstates/blob/master/manual_data/districts/dc.csv)).*