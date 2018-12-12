Tabs can be added to the GitGud Window, where one tab is active at a time. All tabs extend the _Tab_ class, and you must use the _TabAttribute_ to allow the window to find it. You can specify a order you wish the tab to be in if you wish.

**Example Tab:**

```
//Index 0, so before any of the default tabs
[Tab(index = 0)]
public class MyTab : Tab
{
    public override string GetName()
    {
        return "My Tab";
    }
    
    public override void Render(GitGudWindow window)
    {
        //Do stuff
    }
}
```

_The built-in tabs (Changes, History, Settings) are at index 10,20 and 30, so if you choose index 0, your tab will be before any of the built-in tabs._
