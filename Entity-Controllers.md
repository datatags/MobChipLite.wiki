Entity Controllers are a simple way of controlling an entity. You can make them move to a certain location, or look at something else.

Here's an example:

```java
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.EntityBrain;
import me.gamercoder215.mobchip.ai.controller.EntityController;

// Bukkit Imports...

public class MyPlugin extends JavaPlugin {

    public void doActions(Mob m) {
        EntityBrain brain = BukkitBrain.getBrain(m);

        EntityController controller = brain.getController();
        Location target = [...]

        // EntityController has chaining methods, so you can call more than one.
        controller.jump().jump().moveTo(target); // Jumps twice, moves to a location target.
    }

}
```