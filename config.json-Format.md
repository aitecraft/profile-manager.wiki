The file `config.json`, stored in the `resources` directory describes to the Profile Manager, information about the Modpack API (covered in a separate page, link will be added here when it's done), as well as the modpack profile and a few other things.

[Click here for a complete example.](#complete-example)\
Continue reading for detailed information about the config settings.

# API Data

The API Data is specified by a JSON Object, with key `api`. This object has 2 strings, with keys `endpoint` and `index`. The strings point to your modpack's Profile Manager API URL. Information on configuring the API itself will be available later.

Example:
```json
"api": {
    "endpoint": "https://my_modpack.com/pm/api/",
    "index": "index.json"
}
```

# General Default settings

These are configuration options that can be changed by the user, but you can set the default values for.

### `default_mc_dir`
The value should be the directory you would expect most users to have Minecraft installed in. You can use `<appdata>`, which will be replaced by AutoIt's `@AppDataDir`.

Example: `"default_mc_dir": "<appdata>\\.minecraft"`

### `default_lang`
Sets the default language for the Profile Manager. The value must be an `id` specified in `resources/lang/languages.json`.

# Profile Settings

These are used to customize your modpack's launcher profile configuration.

### `profile.main.id`
The ID used for the modpack's launcher profile.

### `profile.main.dir`
The profile root directory. This folder is where Minecraft will run, when your profile is selected. To keep the Minecraft install directory clean, we recommend setting this to a subdirectory within the root Minecraft directory. `<mc_dir>` and `<appdata>` in this string will be replaced by the Minecraft Directory Path and AutoIt's `@AppDataDir`, respectively.

We recommend using something like `<mc_dir>\\my_modpack_id`.

### `profile.jvm.args`
The arguments for the Java Virtual Machine (JVM). You do not need to include the `-Xmx` and `-Xms` arguments as those are handled separately (see below - `default_heap_size`).

### `profile.misc.encoded_icon_file`
The relative path to a file (from the "current directory") containing a Base-64 encoded image, to be used as the profile icon. Works with the new Minecraft Launcher.

## Default Profile Settings

These are configuration options that can be changed by the user, but you can set the default values for.

### `profile.main.name_is_id`
This is used to enable/disable a workaround used by the Profile Manager to maintain compatibility with older versions of the Minecraft Launcher. In those older versions, the profile id and name must be the same value. When this value is set to `true`, the Profile Manager will create a profile with the specified ID in the config file (see above), and use the same ID for the name of the profile. When set to `false`, the Profile Manager will refer to the current language file to set the name as a translated value rather than a general ID.

Note: We tried to use the translated value as both the ID and Name. Unfortunately, when working with Unicode characters, the old launcher seems to have trouble using those values as an ID.

### `profile.jvm.default_heap_size`
The heap size for the JVM, in Megabytes. The specified value is used to create the `-Xmx....M` and `-Xms....M` arguments for the JVM.

# Proprietary Settings

These are settings to enable/disable features of the Profile Manager that while not useful for every modpack, we thought would be great for ours. The settings are specified via a JSON Object, with key **`proprietary`**. This object has 3 keys, and all the keys have boolean values:

### `change_skin_option`

Enables a dropdown menu option to change the player skin. Fetches the URL from the API and opens it in the user's default browser.

Note: You can change the language string and just change this into an option to open any website of your choosing. We used it for opening our skin website, but you can use it for anything else.

### `aitecraft_launcher_import`

Currently unimplemented feature, intended to help the user import their Aitecraft Launcher profile.

### `open_schematics_folder_option`

Adds a "Open Schematics Folder" option to the dropdown menu. Opens `(Modpack Directory)/schematics` when clicked. Highly recommended if your modpack has Litematica.

# Complete Example

```json
{    
    "api": {
        "endpoint": "https://my_modpack.com/pm/api/",
        "index": "index.json"
    },
        
    "default_mc_dir": "<appdata>\\.minecraft",
    "default_lang": "en",
    
    "profile": {
        "main": {
            "id": "My_Modpack",
            "name_is_id": true,
            "dir": "<mc_dir>\\my_modpack"
        },
        "jvm": {
            "default_heap_size": 2048,
            "args": "-XX:+UnlockExperimentalVMOptions -XX:+UseG1GC -Dsun.rmi.dgc.server.gcInterval=2147483646 -XX:G1NewSizePercent=20 -XX:G1ReservePercent=20 -XX:MaxGCPauseMillis=50 -XX:G1HeapRegionSize=32M"
        },
        "misc": {
            "encoded_icon_file": "resources/my_modpack_icon_base64.txt"
        }
    },
    
    "proprietary": {
        "change_skin_option": true,
        "aitecraft_launcher_import": false,
        "open_schematics_folder_option": true
    }
}
```