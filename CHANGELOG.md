## 2.3.1
* Fix deprecations
* Use SPM in example app

## 2.3.0
* Bump purchases_flutter to 12.2.0

## 2.2.0
* Add support for Virtual Currencies APIs (`getVirtualCurrencies`, `getCachedVirtualCurrencies`, `invalidateVirtualCurrenciesCache`)
* Add virtual currency API support with response parsing, caching, and tests.
* Export `ReservedSubscriberAttribute` publicly.
* Add Appstack attribution support through `$appstackId`.
* Populate `latestExpirationDate` from the customer’s expiration dates.
* Wrap subscriber attributes in the expected attributes request payload (fixes `setAttributes`).
* Correctly map subscription periods and micros-based product prices.

## 2.1.0
* Expose `setAttributes` api
* Bump purchases_flutter to 10.9.0
* Flutter 3.47.0 updates


## 2.0.0
Breaking changes:
* Now using RevenueCat Web Billing. Stripe configuration is no longer needed
* Remove `purchase` API. Add `getWebCheckoutUrl` for making purchases
* Remove storeProduct from configs. Config now only support Web Billing API key
* Remove `purchases_dart_stripe` support

## 1.0.5
* Bump purchases_flutter
* Fix metadata parsing
* Change RCHTTP character case
* Remove dead code

## 1.0.4
* Bump purchases_flutter

## 1.0.3
* Update readme links

## 1.0.0
* Initial release
