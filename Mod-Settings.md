Mod settings can be accessed through the CUstomSettings class

# Example

```
CustomSettings customSettings;

void Mod_OnLoad()
{
     customSettings = new CustomSettings();

     customSettings.AddKeybind(this, "togglemenu", "Toggle Menu", KeyCode.None, KeyCode.F4);
     customSettings.AddButton(this, "Example button", buttonAction);
}
```