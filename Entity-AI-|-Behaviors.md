Behaviors are actions that Entities can take based on pre-determined memories. Documentation is available in methods and [EntityMemory](https://gamercoder215.github.io/MobChip/me/gamercoder215/mobchip/ai/memories/EntityMemory.html) for more about how Memories function and what Behaviors need them for.


```java
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.EntityBrain;
import me.gamercoder215.mobchip.ai.behavior.EntityBehavior;

// Bukkit Imports...

public class MyPlugin extends JavaPlugin {
    
    public void updateBehavior(Mob m) {
        EntityBrain brain = BukkitBrain.getBrain(m);
        
        EntityBehavior behavior = BukkitBrain.getBehaviors();
        
        // Subclasses are CreatureBehavior, VillagerBehavior, and WardenBehavior (1.19+) for those interfaces
        // Casting is required
        
        behavior.backupIfClose(3, 1); // Backs up if an entity is within 3 blocks with no speed modifier (1)
        
        // Creature c = ...
        brain = BukkitBrain.getBrain(c);
        CreatureBehavior cbehavior = (CreatureBehavior) brain.getBehaviors();
        
        cbehavior.panic(); // Makes the creature panic
        
    }
    
}