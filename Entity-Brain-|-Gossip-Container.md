A Gossip Container, or Gossip Manager is what Villagers use to determine whether to increase or decrease the price of trades for a player.

There are 5 current Gossip Types:
- Major Negative, increasing trade cost the most
  - Can be applied when harming the villager or another villager
- Minor Negative, increasing trade cost the least
- Trading, the default gossip container with a neutral influence
- Minor Positive, decreasing trade cost the least
- Major Positive, decreasing trade cost the most
  - Can be applied with the "Hero of the Village" effect for 1.13 and above

When applied, these will be slowly decaying every Minecraft day, until they recede to `TRADING`, which is associated with 0.

## Fetch Reputation
"Reputation" is an integer value that can be negative or positive, related to how much the villager favors you. This is modified through Gossip Types, and decays naturally.

```java
import me.gamercoder215.mobchip.VillagerBrain;
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.ai.gossip.EntityGossipContainer;
import me.gamercoder215.mobchip.ai.gossip.GossipType;

public class MyPlugin extends JavaPlugin {

    public static void editGossip(Villager v) {
        VillagerBrain brain = (VillagerBrain) BukkitBrain.getBrain(v);
        
        EntityGossipContainer manager = brain.getGossipContainer();

        Player p = Bukkit.getPlayer("cooldude95");

        // Base Reputation for all Gossip Types
        int rep = manager.getReputation(p);
        
        // Reputation for MAJOR_POSITIVE only
        int majorRep = manager.getReputation(p, GossipType.MAJOR_POSITIVE);

        // Reputation for all negatives only
        int negRep = manager.getReputation(p, GossipType.MAJOR_NEGATIVE, GossipType.MINOR_NEGATIVE);
    }

}

```

## Modify Reputation
This can be used to modify a villager's favor towards anyone.

```java
import me.gamercoder215.mobchip.VillagerBrain;
import me.gamercoder215.mobchip.bukkit.BukkitBrain;
import me.gamercoder215.mobchip.ai.gossip.EntityGossipContainer;
import me.gamercoder215.mobchip.ai.gossip.GossipType;

public class MyPlugin extends JavaPlugin {

    public static void editGossip(Villager v) {
        VillagerBrain brain = (VillagerBrain) BukkitBrain.getBrain(v);
        
        EntityGossipContainer manager = brain.getGossipContainer();

        Player p = Bukkit.getPlayer("cooldude95");

        // Modify Reputation for MINOR_POSITIVE
        int majorRep = manager.put(p, GossipType.MINOR_POSITIVE);

        // Modify Reputation with MINOR_NEGATIVE and a Maximum Decay Type
        int negRep = manager.put(p, GossipType.MINOR_NEGATIVE, 20); // Max refers to the maximum of how much will be decayed
    }

}

```