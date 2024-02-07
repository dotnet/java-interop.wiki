## Official Android Bindings Library Documentation:
- [Binding a Java Library](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library)
- [Customizing Bindings](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library/customizing-bindings)
- [Java Bindings Metadata](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library/customizing-bindings/java-bindings-metadata)
- [Troubleshooting Bindings](https://docs.microsoft.com/en-us/xamarin/android/platform/binding-java-library/troubleshooting-bindings)

## Getting Started
- [Helpful Tools](https://github.com/xamarin/java.interop/wiki/Helpful-Tools) - Some helpful tools for investigating. **\*\*DIAGNOSTIC MSBUILD LOG IS A MUST\*\***
- [Glossary](https://github.com/xamarin/java.interop/wiki/Glossary) - Some common terms used with binding projects.
- [Understanding the Binding Pipeline](https://github.com/xamarin/java.interop/wiki/Understanding-the-Binding-Pipeline) - Understanding the various steps performed in the binding process can help determine where issues are occurring and how to fix them.
- [Metadata Cheat Sheet](https://github.com/xamarin/java.interop/wiki/Metadata-Cheat-Sheet) - Quick reference for commonly used `metadata` constructs.

## Common Binding Issues:
- [Missing Types or Members](https://github.com/xamarin/java.interop/wiki/Missing-Types-or-Members) - Expected Java types or members are missing from the managed bindings.
- [Renaming Namespaces](https://github.com/xamarin/java.interop/wiki/Renaming-Namespaces) - Changes are desired to namespace names created automatically from Java package names.
- [Renaming Namespaces/Types/Members/Parameters](https://github.com/xamarin/java.interop/wiki/Renaming-namespaces-or-types-or-members) - Name changes are desired, for style reasons or due to `CS1001`/`CS0102` compilation errors.
- [Covariant Return Types - Class](https://github.com/xamarin/java.interop/wiki/Covariant-Return-Types-(Class)) - These generally manifest as a `CS0534` compilation error.
- [Covariant Return Types - Interface](https://github.com/xamarin/java.interop/wiki/Covariant-Return-Types-(Interface)) - These generally manifest as a `CS0738` compilation error.
- [Duplicate Events](https://github.com/xamarin/java.interop/wiki/Duplicate-Events) - These generally manifest as a `CS0102` compilation error where the referenced member is a C# `event`.
- [Duplicate EventArgs Classes](https://github.com/xamarin/java.interop/wiki/Duplicate-EventArgs-Classes) - These generally manifest as `CS0111` or `CS0112` compilation errors referencing `EventArgs`.
- [Duplicate Event Handlers](https://github.com/xamarin/java.interop/wiki/Duplicate-Event-Handlers) - These generally manifest as a `CS0102` compilation error where the referenced member ends in `Handler`.
- [Incorrect `override`\\`virtual` Method Modifiers](https://github.com/xamarin/java.interop/wiki/Incorrect-override-or-virtual-Method-Modifiers) - These generally manifest as a `CS0115` compilation error.

## Binding Warnings

> **Note**: Modern development best practices suggest projects should use "warnings as errors" features to ensure that all warnings are rectified. Android bindings projects generally do not play nice with this practice. The tooling will report any Java API that it struggles with as a warning for visibility. In these cases, the API is removed from the binding to ensure the binding compiles and works. The warnings do not affect the correctness of the resulting binding. Unless the removed API is something you need to access from C# it is recommended to ignore the warnings.

- [Warning BG8403](https://github.com/xamarin/java.interop/wiki/Warning-BG8403---Type-Name-Matches-Namespace-Name) - Type name matches namespace name