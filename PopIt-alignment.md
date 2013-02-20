Any additional fields are candidates for new properties in Popolo. All differences must be addressed.

[PopIt](http://popit.mysociety.org/docs) stores [contact details](https://github.com/mysociety/popit/blob/master/lib/schemas/contact-detail.js) on people. However, this contact information would usually be related to their position in an organization. For example, PopIt would usually store their work address, not their home address. It may therefore be preferable to store contact details on memberships (or, even better, posts).

A general difference is that PopIt uses MongoDB dates instead of strings.

* [List of all PopIt schemas](https://github.com/mysociety/popit/tree/master/lib/schemas)

## Person

* [PopIt schema](https://github.com/mysociety/popit/blob/master/lib/schemas/person.js)

### Common fields

* `name`
* [`other_names`](https://github.com/mysociety/popit/blob/master/lib/schemas/other-name.js)
* `other_names.name`
* `summary`
* [`links`](https://github.com/mysociety/popit/blob/master/lib/schemas/link.js)
* `links.url`

PopIt [plans](http://popit.mysociety.org/docs/api/schemas/person-and-organisation) to add start dates and end dates to `other_names`.

### Additional fields

* `contact_details`
* `slug`
* `data`
* `_internal`

### Differences

* Its MongoDB collection is not `popolo_people`
* `other_names.comment` instead of `other_names.note`
* `links.comment` instead of `links.note`
* `personal_details.date_of_birth` instead of `birth_date`
* `personal_details.date_of_death` instead of `death_date`
* PopIt stores images as [image objects](https://github.com/mysociety/popit/blob/master/lib/schemas/image.js)

## Organization

* [PopIt schema](https://github.com/mysociety/popit/blob/master/lib/schemas/organisation.js)

### Common fields

* `name`

### Additional fields

* `slug`
* `summary`
* `images`

### Differences

* Its MongoDB collection is `organisations` not `organizations` or `popolo_organizations`. However, the United Kingdom [chose](http://www.w3.org/TR/vocab-org/#acknowledgements) the spelling "organization" for its own data. According to [a developer blog](http://www.epimorphics.com/web/wiki/organization-ontology-first-draft), "organization" was chosen, because it is the spelling that is acceptable to all versions of English. American English uses a "z", whereas both "z" and "s" spellings are correct in British English. The "z" spelling is preferred by the <abbr title="Oxford English Dictionary">OED</abbr>.

## Membership

* [PopIt schema](https://github.com/mysociety/popit/blob/master/lib/schemas/position.js)

### Common fields

* `start_date`
* `end_date`

### Differences

* Its MongoDB collection is `positions` not `memberships` or `popolo_memberships`
* `title` instead of `name` or `role`, depending on usage
* `person` instead of `person_id`
* `organisation` instead of `organisation_id`

## Address

* [PopIt schema](https://github.com/mysociety/popit/blob/master/lib/schemas/contact-detail.js)

PopIt's contact details act as a key-value store, which is not at all like Popolo.