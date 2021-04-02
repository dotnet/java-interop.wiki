## Official Android Bindings Library Documentation:
- [Binding a Java Library](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library)
- [Customizing Bindings](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library/customizing-bindings)
- [Troubleshooting Bindings](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library/troubleshooting-bindings)

This guide intends to be an updated version of https://gist.github.com/JonDouglas/dda6d8ace7d071b0e8cb, however this is in its early stages, and there is a lot of good information available on that link.

## Getting Started
- [Helpful Tools](https://github.com/xamarin/java.interop/wiki/Helpful-Tools) - Some helpful tools for investigating. **\*\*DIAGNOSTIC MSBUILD LOG IS A MUST\*\***
- [Glossary](https://github.com/xamarin/java.interop/wiki/Glossary) - Some common terms used with binding projects.
- [Understanding the Binding Pipeline](https://github.com/xamarin/java.interop/wiki/Understanding-the-Binding-Pipeline) - Understanding the various steps performed in the binding process can help determine where issues are occurring and how to fix them.
- [Metadata Cheat Sheet](https://github.com/xamarin/java.interop/wiki/Metadata-Cheat-Sheet) - Quick reference for commonly used `metadata` constructs.

## Common Binding Issues:
- [Missing Types or Members](https://github.com/xamarin/java.interop/wiki/Missing-Types-or-Members) - Java types or members are missing from the managed bindings.
- [Covariant Return Types - Class](https://github.com/xamarin/java.interop/wiki/Covariant-Return-Types-(Class)) - These generally manifest as a `CS0534` compilation error.
- [Covariant Return Types - Interface](https://github.com/xamarin/java.interop/wiki/Covariant-Return-Types-(Interface)) - These generally manifest as a `CS0738` compilation error.
- [Duplicate EventArgs Classes](https://github.com/xamarin/java.interop/wiki/Duplicate-EventArgs-Classes) - These generally manifest as `CS0111` or `CS0112` compilation errors referencing `EventArgs`.