# Infrangible Catalog Product List Block Hyvä

Shows the product lists of Infrangible modules with the product cards of a Hyvä theme. Install it with one of these
modules:

- [Catalog Bestseller](https://www.infrangible.dev/modules/catalog-bestseller)
- [Catalog Product Bought](https://www.infrangible.dev/modules/catalog-product-bought)
- [Catalog Product Attribute Relation](https://www.infrangible.dev/modules/catalog-product-attribute-relation)

## How it works

- The products are shown with the template of the theme for product lists, so they look and work like the ones of a
  category: swatches, prices, wish list and cart button.
- Modules that use `infrangible/m2-catalog-product-list-block` need nothing else for Hyvä.
- Hyvä uses the templates of this module instead of the ones of the base module (compatibility module fallback).
- The styles are plain CSS for Tailwind CSS 3 (Hyvä 1.3) and 4 (Hyvä 1.4 and newer).

## Configuration

The module has no settings of its own, it uses the ones of the modules that show the lists.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer
- Hyvä Theme 1.3.11 or newer
- `infrangible/m2-catalog-product-list-block` 1.0

## Installation

```bash
composer require infrangible/m2-catalog-product-list-block-hyva
bin/magento module:enable Infrangible_CatalogProductListBlockHyva
bin/magento setup:upgrade
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

Generate the styles of the Hyvä theme again afterwards (`bin/magento hyva:config:generate`, then `npm run build` in the
folder `web/tailwind` of the theme).

## License

Infrangible Catalog Product List Block Hyvä is licensed under the MIT License - see the LICENSE file for details.
