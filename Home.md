* [[JSON Schema ecosystem]]
* [[ISO 8601:2004 formats]]
* [[RDF in the database]]
* [[RDF in Drupal]]
* [[Miscellaneous specifications]]

## Creating a new class

* Add to `src/stubs` and `src/data`
* Update `Rakefile`, `src/terms.md`
* Add to `examples` (ttl, json), `schemas`, `contexts`, `specs`
* Update:
  * `_includes/navigation.html`
  * `css/style.css`
  * `specs/index.md`
    * Add definition under "Scope"
    * Add to list under "Classes and properties"
    * Add to JSON-LD differences under "Serialization" if any
    * Add to list of properties under "Serialization" if applicable
    * Add to table under "JSON schema and examples"
    * Add to list of properties under "Embedded JSON documents" if applicable
  * `index.md`: Add to list of specifications
  * `appendices/components.md`: Add to list under "Interoperability"
