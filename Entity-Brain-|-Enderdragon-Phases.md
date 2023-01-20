The Ender Dragon Boss uses Phases to modify its movement, and reactions to certain events, such as damage and crystal destruction. This guide will show you how to create your own custom Ender Dragon phases.

## Creating a Phase
The basic creation of an Ender Dragon phase.

```java
import me.gamercoder215.mobchip.ai.enderdragon.CustomPhase;

// Extend CustomPhase
public class MyPhase extends CustomPhase {
    
    public MyPhase(Enderdragon d, NamespacedKey key) {
        super(d, key); // Input the Dragon we're using, and the phase's NamespacedKey
    }

    // Required Methods

    // Returns the Location of where the Dragon should go
    @Override
    public Location getTargetLocation() {
        return Bukkit.getPlayer("DragonFighter87").getLocation();
    }

    // Optional Methods

    // Called on the first tick of this phase, when it starts
    @Override
    public void start() {
         System.out.println("Phase started!");
    }

    // Called on the last tick of this phase, when it ends
    @Override
    public void stop() {
         System.out.println("Phase ended.");
    }

    // Called every tick in between start() and stop() on the server
    @Override
    public void serverTick() {
         // server logic... (spawning, blocks)
    }

    // Called every tick in between start() and stop() on the client
    @Override
    public void clientTick() {
        // client logic... (packets, dialogue)
    }

    // Called when the dragon takes damage during the phase
    @Override
    public float onDamage(EntityDamageEvent.DamageCause cause, float amount) {
        return amount / 2; // Returns how much it should actually take damage, which is half of the original
    }

    // Called when an end crystal is destroyed during the phase
    @Override
    public void onCrystalDestroyed(EnderCrystal c, EntityDamageEvent.DamageCause cause, @Nullable Player destroyer) {
        if (destroyer != null) {
            destroyer.sendMessage("HOW DARE YOU!!!!");
        }
    }
}
```

## Applying a Custom Phase
Custom Phases do not need to be registered and can be applied out-of-the-box.

```java
import me.gamercoder215.mobchip.DragonBrain;
import me.gamercoder215.mobchip.bukkit.BukkitBrain;

public class MyPlugin extends JavaPlugin {
   
    public static void setCustomPhase(EnderDragon dragon) {
         DragonBrain brain = (DragonBrain) BukkitBrain.getBrain(dragon);
         NamespacedKey key = new NamespacedKey(this, "my_phase");

         brain.setCustomPhase(new MyPhase(dragon, key));
    }
}
```