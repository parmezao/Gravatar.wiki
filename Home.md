## How to use

#### Add package
```
dotnet add package Parmex.Gravatar
```

#### Code 
```csharp

using Parmex.Gravatar;

public class MyClass 
{
    public void MyMethod(string email)
    {
        var gravatar = email.ToGravatar(); 
    }
}
```

