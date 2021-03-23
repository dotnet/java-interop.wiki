Imagine the following Java code:

```
public interface Cloneable
{
    object clone ();
}

public class MyObject : Cloneable
{
    public MyObject clone ()
    {
        return new MyObject ();
    }
}
```

The `MyObject.clone ()` method implements `Cloneable.clone ()` as required by the `Cloneable` interface, however it changes the return type from `object` to `MyObject`.  Changing the return type to a more specific type (`MyObject` inherits `object`) is called a covariant return type.  This is allowed in Java, however it is not allowed in C#.

This scenario is implementing an interface. A similar scenario is overriding an `abstract` class method: [Covariant Return Types (Class)](https://github.com/xamarin/java.interop/wiki/Covariant-Return-Types-(Class)).

The above example generates the following C# code:
```
// Metadata.xml XPath class reference: path="/api/package[@name='my.package']/class[@name='MyObject']"
[global::Android.Runtime.Register ("my/package/MyObject", DoNotGenerateAcw=true)]
public partial class MyObject: global::Java.Lang.Object, Java.Lang.ICloneable
{
    // Metadata.xml XPath method reference: path="/api/package[@name='my.package']/class[@name='MyObject']/method[@name='clone']"
    [Register ("clone", "()Lmy/package/MyObject;", "GetCloneHandler")]
    public virtual unsafe global::My.Package.MyObject Clone ()
    {
	...
    }
}
```

That is, looking at the generated code, you can see that the `Clone` method was generated, however it does not have the correct return type for C# to count it as implementing the interface method.

Compiling causes a C# error:
```
Error CS0738 'MyObject' does not implement interface member 'Java.Lang.ICloneable.Clone()'. 'MyObject.Clone()' cannot implement 'Java.Lang.ICloneable.Clone()' because it does not have the matching return type of 'Java.Lang.Object'.
```

In order to fix this, we need to instruct the Java-to-C# code generator to use `Java.Lang.Object` as a return type instead of `My.Package.MyObject`.  This can be done with the `managedReturn` type of `metadata`, which changes the "managed" (C#) method "return" type.  Using the XPath specified in the generated method above, the `metadata` would look like this:

```
<attr path="/api/package[@name='my.package']/class[@name='MyObject']/method[@name='clone']" name="managedReturn">Java.Lang.Object</attr>
```

(Note `Java.Lang.Object` is the C# representation of Java's `object` class.)

With this `metadata` in place, the following C# is generated, which satisfies the `ICloneable` interface:

```
// Metadata.xml XPath method reference: path="/api/package[@name='my.package']/class[@name='MyObject']/method[@name='clone']"
[Register ("clone", "()Ljava/lang/Object;", "GetCloneHandler")]
public virtual unsafe global::Java.Lang.Object Clone ()
{
    ...
}
```