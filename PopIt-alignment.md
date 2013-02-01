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

PopIt also plans to add start dates and end dates to `other_names`.

### Additional fields

PopIt defines the following additional fields:

* `slug`
* `data`
* `_internal`

### Differences

* `other_names.comment` instead of `other_names.note`
* `links.comment` instead of `links.note`
* `personal_details.date_of_birth` instead of `birth_date`
* `personal_details.date_of_death` instead of `death_date`
* `contact_details`
* PopIt stores an array of [image objects](https://github.com/mysociety/popit/blob/master/lib/schemas/image.js) on `images`
