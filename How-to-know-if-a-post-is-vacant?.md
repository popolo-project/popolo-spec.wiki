In OpenStates, the solution is to determine the posts using the [Districts API](http://openstates.org/api/districts/) and to remove any posts for which there is a matching active legislator to get the list of vacant posts. PopIt has a related [open issue](https://github.com/mysociety/popit/issues/234).

Popolo solves this issue by having an explicit Post class.