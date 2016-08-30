`SettingManager` is a powerful system for managing engine & game related configuration options.

### Setting file format
Settings are stored in a .json file. The format allows for good organization of individual configuration values.

A setting "path" consists of three separate parts:
1. File, the file the setting resides in
2. Path, path through setting groups
3. Setting, the setting entry itself

`filename@Group|AnotherGroup|settingValue`

This particular example path would produce a file "filename.json" with the following contents:

``` JSON
{
    "Group": {
        "AnotherGroup": {
            "settingValue": ""
        }
    }
}
```

### Fetching settings
`SettingManager` has a static template function `get()`, which takes two arguments. The single template argument is the type of the setting you wish to fetch. Types `bool`, `int`, `unsigned int`, `float`, `double` and `std::string` are supported.

The first argument is the setting path, and the second is a default value. You'll need to always provide the default value in case the entry doesn't exist yet.

### Setting settings
Setting a setting works almost identically to getting a setting, but even if the setting already exists, it is always replaced with the new value.

The method for for setting a setting is, unsurprisingly, `set()`:
```C++
jop::SettingManager::set<bool>("<setting path>", true);
```

### Setting callbacks
Setting callbacks can be used when you need to know when a specific setting changes. To define one, derive your own class from `jop::SettingCallback`:

```C++
class MyCallback : public jop::SettingCallback<bool>
{
    void valueChanged(const bool& newValue) override
    {
        // The setting has changed, do stuff with the new value...
    }
}

// ...

static MyCallback callback;
jop::SettingManager::registerCallback("setting path", callback);
```

When callback objects are destroyed, they are automatically unbound from `SettingManager`.

### DynamicSetting
`DynamicSetting` is a convenience class which derives from SettingCallback. It can be used as a value which automatically changes depending on the value of the setting it corresponds to.

To create a dynamic setting, define one as such:
```C++
jop::DynamicSetting<bool> mySetting("<settingPath>", false);
```

You may then fetch the value using the member variable `value`:
```C++
while (mySetting.value)
{
    // Do stuff when mySetting is true
}

// There's also a conversion operator
// No need to explicitly refer to the value variable
if (mySetting)
{
    // ...
}
```