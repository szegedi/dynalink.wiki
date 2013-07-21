# Changes in 0.7 compared to 0.6

## Minor new features

* `BeansLinker` now exposes methods to retrieve all known names of dynamically accessible properties and methods: `getReadableInstancePropertyNames(Class)`, `getWritableInstancePropertyNames(Class)`, `getInstanceMethodNames(Class)`, `getStaticReadablePropertyNames(Class)`,  `getStaticWritablePropertyNames(Class)`, and `getStaticMethodNames(Class)`.

## Improvements and fixes

* Caller-sensitive JDK methods (those with `@sun.reflect.CallerSensitive` annotation) introduced in Oracle JDK 7u25 are correctly handled by Dynalink.
* Fixed a bug in matching explicit method types to overloads. 
* Fixed a bug in reporting the call site location in `DynamicLinker.getRelinkedCallSiteLocation()`.

## Backwards incompatible changes

* `DynamicLinker.getRelinkedCallSiteLocation()` was renamed to `DynamicLinker.getLinkedCallSiteLocation()` to reflect that it can be used on first link event too. The old method name is kept around as deprecated for a while.