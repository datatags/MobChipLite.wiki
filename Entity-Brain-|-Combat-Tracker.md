The Combat Tracker allows for an advanced method of keeping track of an Entity's Combat Data. This guide will show you how to use an Entity's Combat Tracker.

```java
import me.gamercoder215.mobchip.EntityBrain;
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.combat.CombatEntry;
import me.gamercoder215.mobchip.combat.CombatLocation;
import me.gamercoder215.mobchip.combat.EntityCombatTracker;

public class MyPlugin extends JavaPlugin {
    
    public static void zombieCombatTracker(Zombie z) {
        EntityBrain brain = BukkitBrain.getBrain(z);

        EntityCombatTracker tracker = brain.getCombatTracker();

        // Fetches how long, in ticks, the entity has been in combat
        int combatDuration = tracker.getCombatDuration();

        if (tracker.isInCombat()) {
            // do something...
        }

        // Fetches the latest combat entry
        CombatEntry latest = tracker.getLatestEntry();

        if (latest.getFallDamage() > 5) {
            // do something else...
        }
        
        // Fetches the specific location in combat that a Mob can prepare for
        CombatLocation type = latest.getCombatLocation();

        if (type == CombatLocation.LADDER) {
            // do another thing...
        }        
    }
}
```