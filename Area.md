This is the beginning of a draft for a Popolo Area class. See [issue #21](https://github.com/opennorth/popolo-standard/issues/21).

## 1. Scope

<dl>
  <dt>Area</dt>
  <dd>A bounded area, like an administrative boundary</dd>
</dl>

## 2. Use Cases & Requirements

<h2 id="Area">2.1. Area</h2>

The Area class should have properties for:

1. name

    >Canada

1. parent area

    >Ontario is part of Canada.

***

This is the beginning of a draft for a survey of existing standards.

* [`schema:Place`](http://schema.org/Place) can describe a hierarchy of areas with `schema:containedIn`.
* [`schema:GeoShape`](http://schema.org/GeoShape) uses [GeoRSS](http://georss.org/Main_Page).