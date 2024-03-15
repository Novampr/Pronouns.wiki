Example (Bukkit):

```java
public class MyPlugin extends JavaPlugin {
    @Override
    public void onEnable() {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        getLogger().info(personsPronouns);
    }

    @Override
    public void onDisable() {
        // Plugin shutdown logic
    }
}
```

Example (Sponge):

```java
@Plugin("myplugin")
public class MyPlugin {
    @Inject
    public Logger logger;

    @Listener
    public void onServerStart(final StartedEngineEvent<Server> event) {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        logger.info(personsPronouns);
    }
}
```

Example (Fabric):
```java
public class MyMod implements DedicatedServerModInitializer {
    @Override
    public void onInitializeServer() {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        logger.info(personsPronouns);
    }
}
```

Example (Velocity):
```java
@Plugin(id="myplugin")
public class MyPlugin {
    @Inject
    public Logger logger;

    @Subscribe
    public void onProxyInitialization(ProxyInitializeEvent event) {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        logger.info(personsPronouns);
    }
}
```

Example (Bungee):
```java
public class MyPlugin extends Plugin {
    @Override
    public void onEnable() {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        getLogger().info(personsPronouns);
    }
}
```

Example (Minestom):
```java
public class MyPlugin extends Extension {
    @Override
    public void initialize() {
        String personsPronouns = PronounsAPI.getInstance().getPronouns(null); //TODO: Put a functional UUID in, null won't work!
        getLogger().info(Component.text(personsPronouns));
    }
}
```