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
  * Document under "Standard reuse" in `specs` different range restrictions for simplicity
  * Document under "Serialization" in `specs` different terms for consistency and clarity
* Update:
  * `_includes/navigation.html`: Add to dropdown
  * `appendices/components.md`: Add to list under "Interoperability"
  * `css/style.css`: Add `.<class>-page` selectors
  * `specs/index.md`
    * Add definition under "Scope"
    * Add to list under "Classes and properties"
    * Add to JSON-LD differences under "Serialization" **if any**
    * Add to list of properties under "Serialization" **if applicable**
    * Add to table under "JSON schema and examples"
    * Add to list of properties under "Embedded JSON documents" **if applicable**
  * `index.md`: Add to list of specifications
