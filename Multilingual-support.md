Multilingual support should be added to attract greater international, non-English attention. For a website to be available in multiple languages, some MongoDB fields must be translateable. For example, the `name` field on people and organizations should be a hash, like:

```js
{
  en: 'The Right Honourable Stephen Harper',
  fr: 'Le très honorable Stephen Harper'
}
```

Adding multilingual support to the RDF serialization is easy: just add a [language tag](http://www.w3.org/TR/rdf-concepts/#dfn-plain-literal) to a plain literal.

## Translation candidates

* Person
  * name
  * one-line biography
  * biography
  * external links, e.g. for Wikipedia links in different languages
* Organization
  * name
* Address
  * postal address
* Post
  * role
* Membership
  * role

Multilingual support may justify a `Role` class. Maintaining translations on each Post and Membership would be too great a burden; it would be easier to have a `Role` class with a translatable `name` field.

Organization classifications and address types should be taken from controlled vocabularies, which may or may not provide translations of their terms. They can be treated similarly to code lists.

Genders and telephone types are taken from code lists and are expected to be formatted by the application.