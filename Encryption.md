Devlord.Utilities includes a port of an unmaintained open-source library called `Encryptamajig` as well as a few other
encryption tools.

The `Crypt` class includes a tool for creating a new key which you can store as a byte array in your source code in
order to prevent the encryption key from being exposed in a stack dump.

```csharp
[Fact]
public void MakeNewKeyAsString()
{
    var key = Crypt.MakeKey();
    var builder = new StringBuilder("var newKey = new byte[]");
    builder.AppendLine("{");

    int lastIndex = key.Length - 1;

    for (int i = 0; i < key.Length; i++)
    {
        builder.Append("    " + key[i]);
        if (i == lastIndex)
        {
            builder.Append(',');
        }

        builder.AppendLine();
    }

    builder.AppendLine("};");

    // This should print out a code snippet that you can copy and paste into your own code if you need to.
    // Don't store it in a public repository, though!
    Debug.Write(key.ToString());
}
```


To-do: Add dependency injection to allow people to store their keys in an independent location and allow for discovery
at runtime.
