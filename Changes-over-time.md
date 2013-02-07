1. Organizations, posts, areas and people may be added and removed (alive or dead, active or dissolved) over time. Start and end dates ([or an `active` field](https://github.com/opennorth/popolo-standard/issues/9)) can keep track of which instances are extant, as is done for memberships, organizations and people.

1. People may change over time. The `other_names` field handles name changes. An `other_genders` field is [proposed](https://github.com/opennorth/popolo-standard/issues/3) to handle gender changes. There is no current use case for tracking changes in a person's other properties, e.g. contact information.

1. Organizations may change over time. The `other_names` field handles name changes. The standard can't represent changes in organizational hierarchy. The Organization ontology has [terms](http://www.w3.org/TR/vocab-org/#historical-information) to describe changes like mergers, acquisitions, etc.

1. Posts may change over time. In particular, the label for the role may change. This may justify a new `Role` class, already mentioned under [[Multilingual support]].

1. To represent a previously held Post, it is recommended to create an identical Membership with an `org:memberDuring` property.

The [gender over time](https://github.com/opennorth/popolo-standard/issues/3) issues describes the pros and cons of different implementations of tracking changes over time.

## PopIt

* PopIt tracks historical people through a `personal_details.date_of_death` field, similar to Popolo.
* PopIt has an [open issue](https://github.com/mysociety/popit/issues/235) about historical organizations.
* PopIt has an edit history but does not have a change history.

## OpenStates

The [Legislators API](http://openstates.org/api/legislators/) tracks historical legislators with an `active` field. This field determines whether or not a person is in office, not whether the person is alive or dead. Popolo would answer this question by checking if a person holds any current memberships or posts. Legislators sometimes set a `sworn_in_date` field.

The [Committee API](http://openstates.org/api/committees/) only tracks current committees. In the context of US states, historical committee memberships are hard to track, given the general lack of start and end dates for memberships and the frequency of changes to a committee's composition. OpenStates deletes empty and old committees from the `committees` collection, but leaves old memberships on the `old_roles` field of legislator documents. However, if good data were available, OpenStates is open to patching Billy to support historical committees and memberships.

The [Districts API](http://openstates.org/api/districts/) only exposes current districts, until OpenStates determines how best to expose historical districts. A challenge is to map districts to terms in Billy. Legislator documents may refer to historical districts in their `old_roles` field. Historical districts are available from the [boundary service](https://github.com/rhymeswithcycle/represent-boundaries) directly, under boundary sets named, e.g. `ny-upper-2008` and `ny-upper-2012`.

## MapIt

* MapIt [has no versioning of areas](https://github.com/mysociety/popit/issues/193#issuecomment-12362672), so either an old area is updated and its former values are lost, or a new area is created and its history is incomplete.