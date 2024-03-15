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

Full example (Every platform in their respective functions):
```java
// Example:
// Pronouns 1 = He/Him
// Pronouns 2 = They/Them
// Pronouns 3 = She/Her
// Decoration = Pride
UUID uuid = UUID.fromString("4e74f438-1565-43f3-9476-be918d4dec2d"); // Nova's pronouns, is not what is said above
PronounsAPI.getInstance().getPronouns(uuid); // Returns full pronouns (e.g. He/They/She)
PronounsAPI.getInstance().getShortPronouns(uuid); // Returns short pronouns (e.g. He/They)
PronounsAPI.getInstance().getPersonal1(uuid); // Returns the first personal pronoun from the "Pronouns 1" group (e.g. He)
PronounsAPI.getInstance().getPersonal2(uuid); // Returns the first personal pronoun from the "Pronouns 1" group (e.g. Him)
PronounsAPI.getInstance().getPossessive(uuid); // Returns the possessive pronoun from the "Pronouns 1" group (e.g. His)
PronounsAPI.getInstance().getReflexive(uuid); // Returns the reflexive pronoun from the "Pronouns 1" group (e.g. Himself)
PronounsAPI.getInstance().getDecorationType(uuid); // Returns the raw type of decoration (e.g. pride)
PronounsAPI.getInstance().getDecorationTypeMMGradientColor(uuid); // Returns a MiniMessage gradient (e.g. <gradient:#F47C7C:#FFC268:#F7F48B:#A1DE93:#70A1D7:#957DAD>)
PronounsAPI.getInstance().getDecorationResourcePack(uuid); // Returns the resource pack character for the decoration (e.g. <font:pronouns:decorations> </font>) (A space for "pride")
```

Resource Pack character cheat sheet:

Space = "pride"

! = "pride_bi"

" = "pride_pan"

\# = "pride_trans"

$ = "pride_lesbian"

% = "nighttime"

& = "daytime"

' = "cogs"

( = "donator_aurora"

) = "donator_warmth"

\* = "donator_blossom"

\+ = "donator_ribbon"

, = "donator_star"

\- = "donator_strawberry"

. = "df_kanin"

/ = "df_plume"

0 = "catgirl_chief"