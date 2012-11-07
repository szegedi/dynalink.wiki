# Changes in 0.5 compared to 0.4

## Backwards incompatible changes

* `RelinkableCallSite.setRelinkAndInvoke()` is now named `RelinkableCallSite.initialize()`.
* `RelinkableCallSite.setGuardedInvocation()` is now named `RelinkableCallSite.relink()`.
* `RelinkableCallSite` now has a new method that must be implemented, `resetAndRelink()`.

## Major new features

* Detection of frequently relinked call sites. `DynamicLinkerFactory.setMegamorphicRelinkThreshold()` can be used to set the number of times a call site has to be relinked to be considered megamorphic. Once such a call site was detected, subsequent requests to link it will return true from the new method `LinkRequest.isCallSiteMegamorphic()`. Individual linkers can use this flag as a hint that they should try to produce linkage that is more stable (and probably more generic and thus less efficient, but still more efficient than the call site constantly being relinked).

## Minor new features

* `DynamicLinker.getRelinkedCallSiteLocation()` provides access to the location (class name, file, line number) of the call site being relinked on the current thread.

## Improvements and fixes

* There is now more information in Dynalink's JAR file manifest, and a JAR index is also produced.