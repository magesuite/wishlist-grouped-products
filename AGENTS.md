# MageSuite_WishlistGroupedProducts

## Overview

- Module: `MageSuite_WishlistGroupedProducts`
- Namespace: `MageSuite\WishlistGroupedProducts`
- Package: `creativestyle/magesuite-wishlist-grouped-products`
- GitLab repo: `magesuite/wishlist-grouped-products`
- Project: reusable MageSuite module, built for IPET (IPET-338)
- Depends on:
  - `Magento_Wishlist`, `Magento_GroupedProduct` (not declared): plugin targets and the `grouped` type code
  - `MageSuite_Wishlist`: declared in the sequence, but no class from it is used

## Summary

Lets customers move grouped products from the cart to the wishlist: the cart's "Move to Wishlist" action is shown for children of a grouped product even when the child itself is not visible in the catalog, and the wishlist stores the grouped parent instead of the child simple product.

## Features

### 1. Move grouped products from cart to wishlist (IPET-338)

- Why: "Move to Wishlist" in the cart appeared only for simple products
- Entry:
  - `Plugin/Wishlist/Block/Cart/Item/Renderer/Actions/MoveToWishlist/ChangeProductVisibility.php`, after `isProductVisibleInSiteVisibility()` of `Magento\Wishlist\Block\Cart\Item\Renderer\Actions\MoveToWishlist`
  - `Plugin/Wishlist/Model/Wishlist/AddGroupedProductFromAssociatedSimple.php`, before `Magento\Wishlist\Model\Wishlist::addNewItem`
  - both `etc/di.xml` (global), sortOrder 10
- Logic:
  - a cart item whose buy request has `super_product_config.product_type = grouped` counts as visible
  - `addNewItem()` with such a buy request (DataObject, array or JSON string) adds `super_product_config.product_id` (the grouped parent) instead of the passed product; the buy request is kept
- Gotchas:
  - the add plugin is global: every `addNewItem()` call with a grouped `super_product_config` (cart move, API, admin) stores the parent
  - an invalid JSON buy request throws `InvalidArgumentException`

## Tests

- `Test/Integration/Wishlist/Model/WishlistTest.php`: adding a grouped child stores the grouped parent with the original buy request (uses docblock annotations, not PHP attributes)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-wishlist-grouped-products/Test/` (run as in `mgs-cli`)
- Not covered: the cart visibility plugin
