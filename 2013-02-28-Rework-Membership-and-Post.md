## Problem

The Membership and Post models have proven the hardest to get right. From [the survey of existing standards](http://popoloproject.com/data/survey.html), only the [Organization ontology](http://www.w3.org/TR/vocab-org/) provided a sufficiently rich vocabulary for describing the relations between people and organizations. However, there are open issues with how to represent:

* a historical Post

    >The Canadian federal electoral district of Annapolis was abolished in 1914, thereby eliminating the position of Member of Parliament for Annapolis.

* a previously held Post [*[issue 17]*](https://github.com/opennorth/popolo-standard/issues/15)

    >Michael Ignatieff was Member of Parliament for Etobicoke—Lakeshore until 2011.

* a Post held by more than one Person, without overcomplicating the JSON schema [*[issue 16]*](https://github.com/opennorth/popolo-standard/issues/16)

There is also significant overlap in responsibility between the Membership and Post classes, leading to confusion as to when one, the other or both are required or recommended by a particular use case.

## Proposal

A Post is, in many ways, a special Membership. It's a Membership that hangs around even when one of the parties is no longer part of the relation. The following proposal models a Post as something special about a Membership, instead of as something independent of a Membership as we have currently. Summary of changes:

* Posts and memberships are now embedded documents on people and organizations, respectively. Neither needs to explicitly reference the party in the relationship in which they are embedded, e.g. posts do not need an `organization_id` to point to the organization in which they are embedded.
* A Post no longer has a `person_id` property.
* Post gains `start_date` and `end_date` properties, to refer to the posts creation and elimination (if `start_date` and `end_date` are unclear, we can mint new terms)
* Membership gains an optional `post_id` property.

It is still possible to describe:

* the organizational structure of the House of Commons without referring to people
* a simple membership, e.g. "John Doe is a member of the XYZ Party"
* an appointment, e.g. "John Doe is Member of Parliament for Avalon"
* a vacant post

It is now possible to describe:

* a historical Post
* a previously held Post
* multiple people holding the same post, e.g. "Tom, Dick and Harry timeshare the position of Member of Parliament for Avalon"

The only denormalization is the `role` field, which can't be helped, because you need it on the Membership for simple memberships, and you need it on the Post in the absence of a person holding the post.

### Example 1

* Mr. John Q. Public, Esq. is Member of Parliament for Avalon from 2000 to 2004, and then again from 2011.
* The Post of Member of Parliament for Annapolis is historical.

```json
{
  "id": "17cc67093475061e3d95369d",
  "name": "House of Commons",
  "posts": [
    {
      "id": "37cc67093475061e3d95369d",
      "label": "Member of Parliament for Annapolis",
      "role": "Member of Parliament",
      "end_date": "1914"
    },
    {
      "id": "47cc67093475061e3d95369d",
      "label": "Member of Parliament for Avalon",
      "role": "Member of Parliament"
    }
  ]
}
```

```json
{
  "id": "27cc67093475061e3d95369d",
  "name": "Mr. John Q. Public, Esq.",
  "memberships": [
    {
      "id": "57cc67093475061e3d95369d",
      "role": "Member of Parliament",
      "organization_id": "17cc67093475061e3d95369d",
      "post_id": "47cc67093475061e3d95369d",
      "start_date": "2000-01",
      "end_date": "2004-01-01"
    },
    {
      "id": "47cc67093475061e3d95369d",
      "role": "Member of Parliament",
      "organization_id": "17cc67093475061e3d95369d",
      "post_id": "47cc67093475061e3d95369d",
      "start_date": "2011-01-01"
    }
  ]
}
```

## Comments?

*