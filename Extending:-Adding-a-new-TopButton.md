More TopButtons (the small buttons along the top of the window) can be added to the GitGud Window. All topbuttons extend the _TopButton_ class, and you must use the _TopButtonAttribute_ to allow the window to find it. You can specify a order you wish the tab to be in if you wish, and there is an option to enable a flexible space after the button (default off).

**Example TopButton:**

```
//Index 100, so after all of the default buttons
//Also flexible space is enabled
[TopButton(index = 100,flexibleSpaceAfter = true)]
public class MyTopButton : TopButton
{
    public override string GetName()
    {
        return "My TopButton";
    }

    public override bool IsDisabled()
    {
        //Always disable
        return true;
    }

    //Run when button is clicked
    public override void OnClick(GitGudWindow window)
    {

    }

}
```

_The built-in buttons are at indices 10, 20, 30, 40, 50, 60 and 70_