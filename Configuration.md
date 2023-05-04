BoboLibs' configuration library is a powerful and flexible cross-platform wrapper around [md_5 configuration library](https://github.com/SpigotMC/BungeeCord/) inspired by [SimplixStorage](https://github.com/Simplix-Softworks/SimplixStorage) which also provides reload and auto-save capabilities. Also very professional.

```java
Configuration config = ConfigurationBuilder
    // Specifies configuration directory and filename
    // same as .fromFile(new File(getDataFolder(), "config.yml"))
    .fromFile(getDataFolder(), "config.yml")
    // In case configuration is missing, saves the dafault one
    // located in project resources at the specified path
    .saveDefaultFromResource("config.yml")
    // Sets whether auto save should be enabled (default: false)
    // If enabled, any change is immediately persisted to disk
    // (.save() method needs to be called manually otherwise)
    .autoSave(true)
    // I feel like I need to put a comment here just to
    // preserve appropriate symmetry but the effect of
    // this method should be fairly obvious
    .build();
```