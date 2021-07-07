## Draft Release Notes for 11.4

### Issues fixed

#### Bindings projects

- [Java.Interop GitHub PR 851](https://github.com/xamarin/java.interop/pull/851): [generator] Prepend 'JavadocImport-Error' so MSBuild doesn't pick it up as an actual error.
- [Java.Interop GitHub PR 845](https://github.com/xamarin/java.interop/pull/845): [generator] Gracefully handle BindingGeneratorException.
- [Java.Interop GitHub PR 838](https://github.com/xamarin/java.interop/pull/838): [generator] Ensure "global::" is prepended to generic return casts.
- [Java.Interop GitHub PR 836](https://github.com/xamarin/java.interop/pull/836): [generator] Handle multiple @return javadoc values
- [Java.Interop GitHub PR 834](https://github.com/xamarin/java.interop/pull/834): [generator] Fix NRE from return type not getting set for abstract methods with generics.
- [Java.Interop GitHub PR 832](https://github.com/xamarin/java.interop/pull/832): [generator] Fix invalid code generated for EventArgs classes with parameter arrays.
- [Java.Interop GitHub PR 831](https://github.com/xamarin/java.interop/pull/831): [generator] Ensure non-constant static interface fields are generated as interface properties.

