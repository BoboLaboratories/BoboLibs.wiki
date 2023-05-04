## Introduction
BoboLibs YAML configuration library is a powerful and flexible cross-platform wrapper around [md_5 configuration library](https://github.com/SpigotMC/BungeeCord/) inspired by [SimplixStorage](https://github.com/Simplix-Softworks/SimplixStorage) which also provides reload and auto-save capabilities. Also very ✨professional✨.  
<br>

### Main characteristics
- finely tuned for *Minecraft* development (Bukkit, Spigot, Paper, Folia, Bungee, Velocity, etc.), but also compatible with any type of Java project
- flexible and _customizable_ usage in both simple and complex projects (see the examples below)
- _thread-safe_ (expecially useful for Folia projects due to its multithreaded nature)
- easily handles _multiple_ config files
- both manual and _auto save_ support
- fully _reloadable_ configurations

<br>

### Simple usage
  ```java
  Configuration config = ConfigurationBuilder
      .fromFile(getDataFolder(), "config.yml")
      .saveDefaultFromResource("dir/config.yml") // Optional
      .autoSave(true)                            // Optional
      .build();
  
  String data = config.getString("my.data");
  ```

<br>

### Full fledged usage

Describe the configuration files you need by declaring enum fields marked with `@Config` which accepts several options to meet your needs, find out more [here](TODO).

  ```java
  public enum Configs implements ConfigurationDescription {
  
      @Config
      CONFIG,
  
      @Config(path = "configs/gui.yml")
      GUI,
  
      @Config(path = "configs/users.yml", autoSave = true)
      USER_DATA,
      
      @Config(path = "world.yml", defaultResource = "configs/world.yml", autoSave = true)
      WORLD_SETTINGS
  
  }
  ```

<br>

Then proceed by creating a `ConfigurationManager` which will load the files according to the provided enum.  

```java
ConfigurationManger<Configs> configurationManager = new ConfigurationManager<>(getDataFolder(), Configs.class);
configurationManager.onEnable();
```

<br>

The newly create manager can now be used to retrieve single configuration objects and can be used as normal.  

```java
Configuration config = configurationManager.configuration(Configs.GUI);
String guiTitle = config.getString("gui.title");
int guiSize = config.getInt("gui.size");
```

<br>

### Example usage within a Spigot plugin

```java
public final class MyPlugin extends JavaPlugin {

    private ConfigurationManger<Configs> configurationManager;

    @Override
    public void onEnable() {
        configurationManager = new ConfigurationManager<>(getDataFolder(), Configs.class);
        configurationManger.onEnable();
    }

    @Override
    public void onDisable() {
        if (configurationManager != null) {
            configurationManager.onDisable();
            configurationManager = null;
        }
    }

    public @NotNull Configuration getConfiguration(@NotNull Configs config) {
        return configurationManager.configuration(config);
    }

}
```