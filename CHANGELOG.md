# Netgen Rich Text Datatype Bundle changelog

## 3.0.0 (20.12.2026)

* The 3.x line for Exponential Platform Legacy 3.x (eZ Platform 3.3), continuing the former `2.0.x` branch,
  released as `se7enxweb/richtext-datatype-bundle` (replaces `netgen/richtext-datatype-bundle`).
* Requires PHP 7.3 or later and `se7enxweb/ngsymfonytools` ^4.0; branch alias `3.0.x-dev`.
* Carries the Platform 3.3 changes of `2.0.x`: the `EzSystems` namespaces and `ez_richtext_to_html5`, URL links stored
  on the legacy connection, the rich text XML escaped in the legacy edit form, and rich text that is not well-formed
  XML reported as a validation error instead of HTTP 500.

## 1.1.0 (28.11.2017)

* Support for eZ kernel 7.0
* Removed support for eZ kernel < 6.11
* Removed support for eZ Publish legacy < 2017.10
