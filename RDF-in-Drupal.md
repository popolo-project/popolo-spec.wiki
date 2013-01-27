Drupal has the following [RDF mappings](http://groups.drupal.org/node/44094):

A Term is a `skos:Concept`.

* `name` → `skos:prefLabel`

A Node is a `foaf:Document` and a `sioc:Item`.

* `title` → `dc:title`
* `created` → `dc:created` and `dc:date`
* `changed` → `dc:modified`
* `body` → `content:encoded`

A Comment is a `sioc:Post` and a `sioct:Comment`.

* `title` → `dc:title`
* `created` → `dc:created` and `dc:date`
* `changed` → `dc:modified`
* `body` → `content:encoded`
* `parent` → `sioc:reply_of`
