The following changes would bring [Billy](https://github.com/sunlightlabs/billy) closer to the Popolo data standard.

## Rename fields

The following field names are the same used by [vCard 4.0](http://tools.ietf.org/html/rfc6350).

<table>
<caption>Legislators</caption>
<thead>
<tr>
<th>From</th>
<th>To</th>
</tr>
</thead>
<tbody>
<tr>
<td><code>full_name</code></td>
<td><code>name</code></td>
</tr>
<tr>
<td><code>first_name</code></td>
<td><code>given_name</code></td>
</tr>
<tr>
<td><code>middle_name</code></td>
<td><code>additional_name</code></td>
</tr>
<tr>
<td><code>last_name</code></td>
<td><code>family_name</code></td>
</tr>
<tr>
<td><code>suffixes</code></td>
<td><code>honorific_suffix</code></td>
</tr>
</tbody>
</table>

## Add new fields

* Add `honorific_prefix` to `legislators`
* `gender` should be a core field not a `+` field

## Rename collections

* Rename `legislators` to `people`. This change should be made anyhow to reflect the fact that members of the executive branch sometimes appear in this collection, e.g. city mayors.
* Rename `districts` to `areas`

## Add multilingual support

Multilingual support should be added if Billy is to attract greater international, non-English attention. For a website to be available in multiple languages, some MongoDB fields must be translateable. For example, the `name` field on legislators and districts should be a hash, like:

```js
{
  en: 'The Right Honourable Stephen Harper',
  fr: 'Le très honorable Stephen Harper'
}
```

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