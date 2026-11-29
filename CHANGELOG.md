# Changelog

## [Unreleased] — from 7240ccc to 91bdc02 (2026-11-29)

### Added
- **Product-combination coupons**: a coupon can now require other products to be in the order (chosen directly, by category or by custom list). A configurable ratio (unlimited, 1:1 to 5:1) controls how many discounted items are allowed per required item, and the discount is capped accordingly.
- **Custom product lists** can be used (alongside categories) to choose the discounted products, the "must also be present in" cross-reference products, and the required products.
- **AND / OR matching** options for categories and custom lists, plus an opt-in "cross-reference products" setting.
- **Public "discount coupon" page type** that lists discounted products and required products for a combo coupon, with editable descriptions and headings. Only one such page can be created.
- A **minimum order value** is now only applied to whole-order discounts, and a **maximum discount** now also caps product-level discounts.
- Products show the coupons they belong to ("Must Have" coupons) in the CMS Price tab.
- Coupons can now apply a per-item absolute discount multiplied by the number of qualifying items.

### Changed
- Major overhaul of the coupon modifier: order items are processed once and results are cached per coupon. Several coupons can apply at once, and the discounted products are recorded against the modifier.
- The coupon CMS is reorganised into clearer tabs, headings, plain-language labels and help text, with a currency-aware description for the absolute amount.
- Randomly generated codes are now 8 characters (configurable), upper case only, with look-alike characters removed, and use a secure random generator.
- Coupon code is now unique in the database.
- "Apply automatically" and "discount specific products" now default to on.
- Product lists attached to a coupon are rebuilt when it is saved.
- The coupon last-edited time is updated on each save.
- The module now requires `sunnysideup/ecommerce` `5.x-dev` (previously `*`).
- Much of the code now uses strict types and return types.

### Fixed
- Removed cascade deletes that could delete products when a coupon was removed; only the relationships are removed now.
- Fixed a server error when submitting a coupon code.
- Fixed an error with product ID 1.
- If the start date is after the end date, the dates are swapped instead of showing a validation error.
- Fixed many_many relations for custom lists and several discount calculation, display and CMS issues.
- Discount-end-date calculation and cache handling for products were corrected.

### Security
- Coupon codes entered by customers are now HTML-escaped when shown in the cart, emails and invoices.
- The submitted code must be a plain string, is trimmed and limited to 25 characters.

### Dependencies
- `sunnysideup/ecommerce` constraint changed from `*` to `5.x-dev`. The module also now depends on the ecommerce custom product lists module (`CustomProductList`).

### ⚠️ Review carefully
- **Database changes**: many new fields and many_many tables on coupons; `Code` is now a **unique** index, so duplicate existing codes will make `dev/build` fail or need cleaning up first. `SubTotalAmount` was removed from the modifier.
- **Pricing behaviour**: discount calculation was largely rewritten (multiple coupons, ratio caps, absolute discount × quantity, min/max rules). Check totals on real orders before release. Defaults for new coupons changed.
- **Removed/renamed APIs**: `applicableCouponsAndPrice` is now protected; `myDiscountCouponOption` is replaced by `myDiscountCouponOptions`; `updateCouponCodeEntered` now returns an associative array; `LiveSubTotalAmount` is gone; the static `discountCoupontAmount` is renamed; `DiscountCouponAmount()` now always returns a money object. Custom code relying on these may break.
- `maxDiscount`/`MinimumOrderSubTotalValue` are no longer reset for automatic coupons.
- Saving a coupon replaces its product list (`setByIDList`); manual product edits may be overwritten when lists are used.
- Dependency now pinned to a dev branch (`5.x-dev`) with the `minimum-stability` of dev.
- Orders and emails: the coupon name text shown on orders now changes format (uses the coupon title and escaped HTML).

To save time and speed up development, we do not maintain a change log.

Please see commit log on github for changes or contact Sunny Side Up for more information.
