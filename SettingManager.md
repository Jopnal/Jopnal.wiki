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


### Setting callbacks

### Dynamic settings