## Problem

The Membership and Post models have proven the hardest to get right. From [the survey of existing standards](http://popoloproject.com/data/survey.html), only the [Organization ontology](http://www.w3.org/TR/vocab-org/) provided a sufficiently rich vocabulary for describing the relations between people and organizations. However, there are open issues with how to represent:

* a historical Post

    >The Canadian federal electoral district of Annapolis was abolished in 1914, thereby eliminating the position of Member of Parliament for Annapolis.

* a previously held Post [*[issue 17]*](https://github.com/opennorth/popolo-standard/issues/15)

    >Michael Ignatieff was Member of Parliament for Etobicoke—Lakeshore until 2011.

* a Post held by more than one Person, without overcomplicating the JSON schema [*[issue 16]*](https://github.com/opennorth/popolo-standard/issues/16)

* the date on which the Person currently holding a Post starting holding it

There is also significant overlap in responsibility between the Membership and Post classes, leading to confusion as to when one, the other or both are required or recommended by a particular use case.

## Proposal

**Update:** I had previously proposed that a Membership is now an embedded document on Person. However, that makes it very expensive in MongoDB to determine all current members of an organization, since it doesn't have rich subdocument query support.

A Post is, in many ways, a special Membership. It's a Membership that hangs around even when one of the parties is no longer part of the relation. The following proposal models a Post as something special about a Membership, instead of as something independent of a Membership as we have currently.

**Summary of changes:**

* Posts are now embedded documents on organizations. Posts do not need an `organization_id` to point to the organization in which they are embedded.
* A Post no longer has a `person_id` property.
* Post gains `start_date` and `end_date` properties, to refer to the posts creation and elimination (if `start_date` and `end_date` are unclear, we can mint new terms)
* Membership gains an optional `post_id` property.

It is still possible to describe:

* the organizational structure of the House of Commons without referring to people
* a simple membership, e.g. "John Doe is a member of the XYZ Party"
* an appointment, e.g. "John Doe is Member of Parliament for Avalon"
* a vacant post

It is still possible to easily find:

* all people currently holding posts in an organization

It is now possible to describe:

* a historical Post
* a previously held Post
* multiple people holding the same post, e.g. "Tom, Dick and Harry timeshare the position of Member of Parliament for Avalon"
* the date on which the Person currently holding a Post starting holding it

The only denormalization is the `role` field, which can't be helped, because you need it on the Membership for simple memberships, and you need it on the Post in the absence of a Person holding the Post.

### Example 1

* The Post of Member of Parliament for Annapolis is historical.
* Mr. John Q. Public, Esq. was previously Member of Parliament for Avalon from 2000 to 2004, and is now again as of 2011.
* Also starting in 2011, Jane Q. Citizen timeshares as Member of Parliament for Avalon.

```json
// Organization
{
  "id": "1",
  "name": "House of Commons",
  "posts": [
    {
      "id": "3",
      "label": "Member of Parliament for Annapolis",
      "role": "Member of Parliament",
      "end_date": "1914"
    },
    {
      "id": "4",
      "label": "Member of Parliament for Avalon",
      "role": "Member of Parliament"
    }
  ]
}

// Mr. John Q. Public, Esq. and memberships
{
  "id": "2",
  "name": "Mr. John Q. Public, Esq."
}
{
  "id": "5",
  "role": "Member of Parliament",
  "organization_id": "1",
  "person_id": "2",
  "post_id": "4",
  "start_date": "2000-01",
  "end_date": "2004-01-01"
}
{
  "id": "6",
  "role": "Member of Parliament",
  "organization_id": "1",
  "person_id": "2",
  "post_id": "4",
  "start_date": "2011-01-01"
}

// Jane Q. Citizen and memberships
{
  "id": "7",
  "name": "Jane Q. Citizen"
}
{
  "id": "8",
  "role": "Member of Parliament",
  "organization_id": "1",
  "person_id": "7",
  "post_id": "4",
  "start_date": "2011-01-01"
}
```

### Example 2

* Jane Q. Citizen is promoted from member of the Committee on Small Animals to chair.

**Important notes:**

* There is no `post_id` for her mere membership on the committee.
* There is no `role` of "Member" for her mere membership on the committee: the fact that the Membership object exists already implies that she fulfills a role of member on the committee.
* In your own implementation, you do not need to create a post for the position of Chair if you don't want to; do it if it's important for your use case to determine when that position is vacant, for example.

```json
// Committee
{
  "id": "9",
  "name": "Committee on Small Animals",
  "posts": [
    {
      "id": "10",
      "role": "Chair"
    }
  ]
}

// Jane Q. Citizen and memberships
{
  "id": "7",
  "name": "Jane Q. Citizen"
}
{
  "id": "11",
  "role": "Member",
  "organization_id": "9",
  "person_id": "7",
  "start_date": "2009-01-01",
  "end_date": "2012-12-31"
}
{
  "id": "11",
  "role": "Chair",
  "organization_id": "9",
  "person_id": "7",
  "post_id": "10",
  "start_date": "2013-01-01"
}
```

## Comments?

* What are the advantages of having the `posts` embedded in the `organisation`? It would seem to make listing all posts with a certain `role` harder.
