# Using the hologram-framework

Initially this framework have three most important classes to be introduced: [HologramRegistry](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/HologramRegistry.java), [HologramBuilder](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/HologramBuilder.java) and [Hologram](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/Hologram.java).

## [HologramRegistry](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/HologramRegistry.java)
This class is responsible for registering update tasks and hologram listeners.

By default, a created hologram will never update. Because of this, it is necessary to register the HologramRegistry.
```java
import com.github.eokasta.hologram.HologramRegistry;

public class YourPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        HologramRegistry registry = new HologramRegistry(this); // Creates a HologramRegistry with default delay and period time to update task.

        HologramRegistry registry = new HologramRegistry(this, 20L, 20L); // Creates a HologramRegistry without default delay and period time to update task.
    } 

}
```

## [HologramBuilder](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/HologramBuilder.java)
This class is responsible for building a complete hologram with its characteristics.

```java
HologramBuilder builder = new HologramBuilder();
```

### Adding a static line
Static lines are lines that will not change for each player.
```java
builder.addLine("Hello, world");
```

### Adding a dynamic line
Dynamic lines depend on the player who will be viewing them, their function is to show different values ​​for each player.
```java

// Example with player nickname
builder.addDynamicTextLine(Player::getName);

// Other example with player location.
builder.addDynamicTextLine(player -> {
    Location location = player.getLocation();
        return "§eX: " + location.getBlockX() + " | Y: " + location.getBlockY() + " | Z: " + location.getBlockZ();
    }
);
```

### Adding an empty line
As linhas vazias são os espaços entre textos no holograma.

```java
builder.addEmptyLine();
```

### Adding an action
Actions are defined for click interactions on holograms.
```java
// First example to add left click action to hologram.
builder.addAction(HologramInteractAction.LEFT_CLICK, context -> {
        Player player = context.getPlayer();
        player.sendMessage("left click");
    }
);

// Second example to add left click action to hologram.
builder.addLeftClickAction(context -> {
        Player player = context.getPlayer();
        player.sendMessage("left click");
    }
);

// First example to add right click action to hologram.
builder.addAction(HologramInteractAction.RIGHT_CLICK, context -> {
        Player player = context.getPlayer();
        player.sendMessage("right click");
    }
);

// Second example to add right click action to hologram.
builder.addRightClickAction(context -> {
        Player player = context.getPlayer();
        player.sendMessage("right click");
    }
);
```

### Building hologram
After all the features are added, it's time to build the hologram.
```java
Hologram hologram = builder.build(); // Build without register in a HologramRegistry.

Hologram hologram = builder.build(registry); // Build with register on HologramRegistry.
```

## [Hologram](https://github.com/eokasta/hologram-framework/blob/master/framework/src/main/java/com/github/eokasta/hologram/Hologram.java)
This class is responsible for managing the actions of the hologram.
```java
org.bukkit.Location location = ...;
org.bukkit.entity.Player player = ...;

// Spawns the hologram to a location and shows it to all players who can see it.
// It is necessary to summon the hologram before any action.
hologram.spawn(location);

// Completely destroys the hologram, removing it for all players.
hologram.destroy();

// Sets invisibility of the hologram to the player.
hologram.invisible(player);

// Shows all lines of the hologram to the player.
hologram.show(player);

// Teleports the hologram to a new location and updates it for all players who can see it.
hologram.teleportTo(location.clone().add(1, 2, 3));
```