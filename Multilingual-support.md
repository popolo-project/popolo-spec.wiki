Multilingual support should be added to attract greater international, non-English attention. For a website to be available in multiple languages, some MongoDB fields must be translateable. For example, the `name` field on legislators and districts should be a hash, like:

```js
{
  en: 'The Right Honourable Stephen Harper',
  fr: 'Le très honorable Stephen Harper'
}
```

Adding multilingual support to the RDF serialization is easy: just add a optional [language tag](http://www.w3.org/TR/rdf-concepts/#dfn-plain-literal) to a plain literal.