# Netgen Rich Text datatype bundle

## Lines

The Composer package is `se7enxweb/richtext-datatype-bundle`; each line of it serves one generation of
Exponential Platform, from a branch of its own:

| Line | Branch | For |
|---|---|---|
| 1.1 | `1.1` | the eZ Platform 1.x and 2.x era |
| 2.x | `2.x`, `master` | Exponential Platform DXP 4.6 |
| **3.x** | **`3.x`** | **Exponential Platform Legacy 3.x (eZ Platform 3.3, Symfony 5.4 through 7x Synergy 5.4)** |
| 5.x | `5.x` | Exponential Platform DXP 5.x |
| 6.x | `6.x` | Exponential 6 line |

This is the 3.x line. It continues the former `2.0.x` branch, which carried the Platform 3.3 changes (the
`EzSystems` namespaces, `ez_richtext_to_html5`, `se7enxweb/ngsymfonytools` 4) and was only installable as the
development version `2.0.x-dev`. From v3.0.0 it is released, so a project with `minimum-stability: stable` installs it:

```
$ composer require se7enxweb/richtext-datatype-bundle:~3.0.0
```

Exponential Platform Legacy 3.x gets it through `se7enxweb/legacy-bridge` 3.0.0.40 and later.

This bundle implements legacy eZ Publish datatype counterpart of rich text field type (`ezrichtext`) from eZ Platform.

The point of the datatype is to enable eZ Publish Legacy to edit and publish content which has a rich text field.

As it is not possible to use Alloy Editor outside of eZ Platform UI, this bundle only shows the raw XML content of the field in a text area.

It is, however, possible to manually change the data in the text area and it will be persisted (together with relations and links to embedded content).

The bundle is still in prototype phase, but basic tests showed it working correctly.

## Install instructions

1. Install the bundle via Composer:

    ```
    $ composer require se7enxweb/richtext-datatype-bundle:~3.0.0
    ```

2. Activate the bundle in your `app/AppKernel.php`:

    ```php
    $bundles = array(
        ...

        new Netgen\Bundle\RichTextDataTypeBundle\NetgenRichTextDataTypeBundle(),

        ...
    );
    ```

3. Activate legacy `ezrichtext` and `ngsymfonytools` extensions in your `site.ini.append.php` in eZ Publish Legacy:

    ```ini
    [ExtensionSettings]
    ActiveExtensions[]=ngsymfonytools
    ActiveExtensions[]=ezrichtext
    ```

4. Regenerate eZ Publish Legacy autoloads (if not done automatically by Composer post install/update scripts):

    ```
    $ php app/console ezpublish:legacy:script bin/php/ezpgenerateautoloads.php
    ```

4. Clear the caches:

    ```
    $ php app/console cache:clear
    ```

5. Bundle is ready for usage in eZ Publish Legacy, including adding `ezrichtext` attribute to your classes, editing content with the attribute as well as rendering via `attribute_view_gui`.

## Changelog

[See all changes here](CHANGELOG.md).

## Copyright

Copyright (C) 1998 - 2026 Exponential Foundation and 7x; All rights reserved.

The copyright notices of the original authors stay valid.
