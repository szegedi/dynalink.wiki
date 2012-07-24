# Changes in 0.4 compared to 0.3

## Major new features

_none yet_

## Minor new features

* org.dynalang.dynalink.support.NameCodec class for standardized name mangling/demangling as per John Rose's ["Symbolic Freedom in the VM"](https://blogs.oracle.com/jrose/entry/symbolic_freedom_in_the_vm) article. Demangling works automatically as long as you use CallSiteDescriptorFactory.tokenizeName(), mangling needs to be done from your language compiler's bytecode emitter using NameCodec.encode().

## Improvements and fixes

_none yet_