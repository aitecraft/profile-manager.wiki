The Files API is used by the Profile Manager client to download and update the modpack files.

# Files API Structure
Unlike the `config.json` and API formats, the Files API has no fixed key names. Instead, the root object has many children objects, where the key name of each child corresponds to a single file. The key name is the file name itself (including path, relative to the modpack directory). So for a file `sodium.jar` inside the `mods` folder, the key name would be `mods/sodium.jar`. The value of this key, which is an object, then describes the file itself. The file object currently supports 3 fields, where 2 are required and 1 is optional.

## Files API Required Fields

### `last_updated_version`
Number, must be positive integer. The most recent version in which the file was updated.

### `url`
String. The URL to download the file. This must be a direct link. You can use a CDN like Cloudinary to get free direct link URLs. The URL file name does not need to match the file name specified in the object key.

## Files API Optional Fields

### `condition`
This object is used to define additional conditions for whether or not the client should download the file. Only the `optimizer_mod` condition is currently available. Example:
```json
"condition": {
    "optimizer_mod": "caffeine_mc"
}
```

# Complete Example

```json
{
  "mods/sodium-fabric-mc1.16.4-0.1.1-SNAPSHOT.jar": {
    "last_updated_version": 4,
    "url": "https://my_modpack.com/files/mods/1.16.5/sodium-fabric-mc1.16.4-0.1.1-SNAPSHOT.jar",
    "condition": {
      "optimizer_mod": "caffeine_mc"
    }
  },
  "mods/optifabric-1.9.6.jar": {
    "last_updated_version": 4,
    "url": "https://my_modpack.com/files/mods/1.16.5/optifabric-1.9.6.jar",
    "condition": {
      "optimizer_mod": "optifine"
    }
  },
  "mods/fabric-api-0.32.0+1.16.jar": {
    "last_updated_version": 4,
    "url": "https://my_modpack.com/files/mods/1.16.5/fabric-api-0.32.0_1.16.jar"
  },
  "mods/CustomSkinLoader_Fabric-14.13-SNAPSHOT-214.jar": {
    "last_updated_version": 4,
    "url": "https://my_modpack.com/files/mods/1.16.5/CustomSkinLoader_Fabric-14.13-SNAPSHOT-214.jar"
  },
  "CustomSkinLoader/CustomSkinLoader.json": {
    "last_updated_version": 1,
    "url": "https://my_modpack.com/files/CustomSkinLoader/CustomSkinLoader.json"
  },
  "config/sodium.json5": {
    "last_updated_version": 2,
    "url": "https://my_modpack.com/files/config/sodium.json5"
  }
}
```