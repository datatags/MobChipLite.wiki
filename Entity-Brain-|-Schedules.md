Schedules are actions that an Entity Performs every Minecraft Day between 0 and 24,000 ticks. Actions are assigned to an `Activity` that the entity will repeat **every tick** in between activities.

```java
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.EntityBrain;
import me.gamercoder215.mobchip.ai.scheduling.*;

public class MyPlugin extends JavaPlugin {
    
    public void updateSchedule(Mob m) {
        EntityBrain brain = BukkitBrain.getBrain(m);
        
        EntityScheduleManager manager = brain.getScheduleManager();
        manager.setDefaultActivity(Activity.IDLE); // Set the default Activity to IDLE
        
        Schedule simple = DefaultSchedules.SIMPLE; // Default Built-In Schedules are available in the bukkit module
        manager.setSchedule(simple);
        
        // Creates your own Custom Schedule
        Schedule custom = Schedule.builder()
                .addActivity(0, Activity.IDLE) // Idle at 0 ticks
                .addActivity(11000, Activity.PLAY) // Play at 11,000 ticks
                .addActivity(18000, Activity.REST) // Rest at 18,000 ticks
                .build();
        
        // Schedules will be executed at their specified tick and will repeat the action according to the manager until another activity is available on that tick
        manager.setSchedule(custom);
        
        // Add Actions for specified Activities
        manager.put(Activity.PLAY, en -> Bukkit.getLogger().info("Playing!")); // Activities run EVERY TICK until another is available
        
        // Schedules run automatically
        
        // Overrides the current running activity from the schedule
        manager.useDefaultActivity(); // Uses the default activity as the running activity
        manager.setRunningActivity(Activity.REST); // Sets the running activity to REST
        
    }
    
}
```
