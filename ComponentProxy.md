ComponentProxies are an easy way of quickly proxying MonoBehaviours from the game's assemblies for use in Unity Editor. Since we can't directly use the game's scripts these will act as a way of storing the editor data and then initializing the proper component and copying that data over on run-time.  
You do not need to use a ComponentProxy for your own custom scripts.

Example:
```CS
public class MyProxy : ComponentProxy
{

    // Add your serialized fields. These are what will show up in the Unity Editor
    public int MyInt;
    public string MyString;

    protected override bool InitializeComponent()
    {
        // Your code to create and initialize the proxied elements go here.
        // In this case, we're going to proxy a fictional component then copy the serialized data from the editor over to it.
        var proxied = gameObject.AddComponent<MyFictionalComponent>();
        proxied.MyInt = MyInt;
        proxied.MyString = MyString;

        // Lastly, return true to signify we want to delete the proxy script from the object when finished
        return true;
    }
}
```

**IMPORTANT**:  
Your proxy class can use types from the game's assemblies _inside_ a method, but it cannot have methods, fields, or properties that return or have parameters of types from the game's assemblies. This is an issue with the Unity Editor since it loads type definitions for methods, fields and properties and cannot find them.