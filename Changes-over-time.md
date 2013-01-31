1. To represent a previously held Post, it is recommended to create an identical Membership with an `org:memberDuring` property. PopIt's `positions` collection and Billy's `roles` and `old_roles` fields map to memberships.

## OpenStates

The [Committee API](http://openstates.org/api/committees/) only tracks current committees. In the context of US states, historical committee memberships are hard to track, given the general lack of start and end dates for memberships and the frequency of changes to a committee's composition. OpenStates deletes empty and old committees from the `committees` collection, but leaves old memberships on the `old_roles` field of legislator documents. However, if good data were available, OpenStates is open to patching Billy to support historical committees and memberships.

The [Districts API](http://openstates.org/api/districts/) only exposes current districts, until OpenStates determines how best to expose historical districts. A challenge is to map districts to terms in Billy. Legislator documents may refer to historical districts in their `old_roles` field. Historical districts are available from the [boundary service](https://github.com/rhymeswithcycle/represent-boundaries) directly, under boundary sets named, e.g. `ny-upper-2008` and `ny-upper-2012`.
