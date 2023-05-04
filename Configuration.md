BoboLibs configuration library is a powerful and flexible cross-platform wrapper around [md_5 configuration library](https://github.com/SpigotMC/BungeeCord/) inspired by [SimplixStorage](https://github.com/Simplix-Softworks/SimplixStorage) which also provides reload and auto-save capabilities. Also very ✨professional✨.

It can be used in both simple and complex projects, thanks to its flexible way of managing multiple configuration files.
<details open>
  <summary>It can be as simple as</summary>

  ```java
  Configuration config = ConfigurationBuilder
      .fromFile(getDataFolder(), "config.yml")
      .saveDefaultFromResource("dir/config.yml") // Optional
      .autoSave(true)                            // Optional
      .build();
  ```
</details>

<details open>
  <summary>or as complex as</summary>

  ```java
  public enum Configs {
  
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
</details>

where single configurations can be loaded and retrieved as follows

```java
ConfigurationManger<Configs> configurationManager = new ConfigurationManager<>(getDataFolder(), Configs.class);
configurationManager.onEnable();

Configuration config = configurationManager.configuration(Configs.GUI);
String guiTitle = config.getString("gui.title");
int guiSize = config.getInt("gui.size");
```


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