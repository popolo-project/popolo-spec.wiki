* [[JSON Schema ecosystem]]
* [[ISO 8601:2004 formats]]
* [[RDF in the database]]
* [[RDF in Drupal]]
* [[Miscellaneous specifications]]

## Creating a new class

* Add to `src/stubs` and `src/data`
* Update:
  * `Rakefile`: Add to list under default task
  * `src/terms.md`: Add to list under "Classes" and add section
* Add to `examples` (ttl, json), `schemas`, `contexts`, `specs`
  * Document under "Standard reuse" different range restrictions for simplicity
  * Document under "Serialization" different terms for consistency and clarity
* Update:
  * `_includes/navigation.html`: Add to dropdown
  * `appendices/components.md`: Add to list under "Interoperability"
  * `css/style.css`: Add `.<class>-page` selectors
  * `specs/index.md`
    * Add definition under "Scope"
    * Add to table under "Standard reuse", if any new vocabularies
    * Add to list under "Classes and properties"
    * Update the [diagram](http://yuml.me/edit/730bfbbb) under "Classes and properties", if any new links
    * Add to list of JSON-LD differences under "Serialization", including the table
    * Add to table under "JSON schema and examples"
    * Add to list of properties under "Embedded JSON documents" **if applicable**
  * `index.md`: Add to list of specifications
