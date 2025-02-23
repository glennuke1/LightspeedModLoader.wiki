# Developing

Since LML mod development is almost exactly the same as MSCLoader mod development, its very easy to create mods and port mods for LML (assuming you came from MSCLoader)

This is why MSCLoader mods work flawlessly on LML, since the structure of LML mods are identical to MSCLoader mods

You can call methods from MSCLoader.dll and most, if not all will work virtually the same

LML implements classes and methods too, such as **LoadAssets** and **MakePickable()**

The [MSCLoader mod development documentation](https://github.com/piotrulos/MSCModLoader/wiki#for-modders) will apply to developing LML mods too (apart from creating the mod project and installing mscloader)

# Example code using

```
public override void ModSetup()
{
    SetupFunction(Setup.OnLoad, Mod_OnLoad);
}

private void Mod_OnLoad()
{
    //These both will do the exact same thing as ModConsole is modified to call LML_Debug methods
    ModConsole.Log("Hello World!");
    LML_Debug.Log("Hello World!");
}
```