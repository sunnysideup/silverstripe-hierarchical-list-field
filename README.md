# Hierarchical List Form Field

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-hierarchical-list-field.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-hierarchical-list-field)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-hierarchical-list-field/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-hierarchical-list-field/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-hierarchical-list-field/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-hierarchical-list-field?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/hierarchical-list-field/version)](https://packagist.org/packages/sunnysideup/hierarchical-list-field)
[![License](https://poser.pugx.org/sunnysideup/hierarchical-list-field/license)](https://packagist.org/packages/sunnysideup/hierarchical-list-field)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/hierarchical-list-field/d/monthly)](https://packagist.org/packages/sunnysideup/hierarchical-list-field)

## TL;DR

Use this field like this:

```php

class MyDataObject extends DataObject {

    public function getCMSFields() {
        $fields = parent::getCMSFields();
        $array = [
            'Fruit' => [
                'Apples' => [
                    'Granny Smith' => [
                        '<strong>Color</strong>: Green',
                        '<strong>Flavor</strong>: Tart',
                    ],
                    'Red Delicious' => [
                        '<strong>Color</strong>: Red',
                        '<strong>Flavor</strong>: Sweet',
                        '<a href="https://test.com">More Information on the Red Delicious</a>',
                    ],
                    'Golden Delicious',
                ],
                'Oranges' => [
                    'Navel',
                    'Valencia',
                ],
                'Bananas' => [
                    'Cavendish',
                    'Lady Finger',
                ],
            ],
            'Vegetables' => [
                'Root' => [
                    'Carrot',
                    'Beet',
                    'Radish',
                ],
                'Leafy' => [
                    'Lettuce',
                    'Spinach',
                    'Kale',
                ],
                'Cruciferous' => [
                    'Broccoli',
                    'Cauliflower',
                    'Brussels Sprouts',
                ],
            ],
        ]
        $fields->addFieldToTab('Root.Main', new HierarchicalListField('MyField', 'My Field', $array));
        return $fields;
    }

}
```

### Outstanding issues (Silverstripe 6 review)

- src/HierarchicalListField.php: keys/values are output as raw HTML (by design, XSS if fed user data); callers must escape untrusted data with `Convert::raw2xml()` - low/medium.
- the usage example above passes 3 arguments to the constructor, which only accepts `($name, $array)` - minor.

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/hierarchical-list-field
```

### Configuration

In the `_config` folder you will find the `hierarchical-list-field.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `hierarchical-list-field.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
