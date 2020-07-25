ComponentProxies are a quick shortcut to creating a component for the editor to represent a different component in the game.  
You only need to proxy a component if you are directly proxying a MonoBehaviour from the game's assemblies, or expanding a single component into multiple components or a whole object. Otherwise, you can create a MonoBehaviour normally. 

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