## 3.0.2 - 2025-10-22

### Breaking Changes
* Migrated to Flutter v2 embedding API for Android
* **Removed Flutter 1.x support** - apps using Flutter 1.x must stay on version 2.0.0

### Bug Fixes
* Fixed critical null pointer exception in Android implementation when activity is not yet attached
* Fixed tab character inconsistency in import statements

### Improvements
* Full compatibility with Flutter 3.x and later
* Cleaner plugin architecture using modern Flutter APIs
* Proper activity lifecycle handling in v2 embedding
* No changes to Dart API - same public interface

## 2.0.0

* Migrate to AndroidX.
* Fix iOS crash. Thanks to @KaYBlitZ for the PR.
* Adds check for canOpenURL on iOS. Thanks to @hugey010 for the PR.

## 1.0.1

* Add iOS support

## 0.2.0

* Make the package Id optional.

## 0.1.0

* Initial Open Source release for Android.
