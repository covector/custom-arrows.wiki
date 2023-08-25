You need to inherit the base CustomArrow class and register it in the ArrowRegistry.
## Inheriting CustomArrow
Empty framework:
```java
package dev.covector.customarrows.arrow;

import org.bukkit.Color;
import org.bukkit.Location;
import org.bukkit.entity.Arrow;
import org.bukkit.entity.Entity;
import org.bukkit.entity.Player;
import org.bukkit.entity.LivingEntity;
import org.bukkit.block.BlockFace;

import java.util.ArrayList;

public class ExampleArrow extends CustomArrow {
    private static Color color = Color.fromRGB(255, 255, 255);
    private static String name = "Example Arrow";

    public ExampleArrow() {
    }

    public void onHitGround(Player shooter, Arrow arrow, Location location, BlockFace blockFace) {
    }

    public void onHitEntity(Player shooter, Arrow arrow, Entity entity) {
    }

    public double ModifyDamage(Player shooter, Arrow arrow, LivingEntity entity, double damage) {
        return -1;
    }

    public Color getColor() {
        return color;
    }
    
    public String getName() {
        return name;
    }

    public ArrayList<String> getLore() {
        ArrayList<String> lore = new ArrayList<String>();
        return lore;
    }
}
```

### Color
The color of the potion effect particle trail while the arrow is in the air.

### Name
Display name of the custom arrow item

### onHitGround
Called when the arrow hit the ground.

```java
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;

...

// Example
public void onHitGround(Player shooter, Arrow arrow, Location location, BlockFace blockFace) { // give glow effect for 3 seconds to all entities within 3 blocks radius
    for (Entity entity : location.getWorld().getNearbyEntities(location, 3, 3, 3)) { // get all entities within 3 block radius
        if (!(entity instanceof LivingEntity)) { // check if entity is a living entity
            return;
        }
        LivingEntity livingEntity = (LivingEntity) entity; // cast it to the living entity type
        livingEntity.addPotionEffect(new PotionEffect(PotionEffectType.GLOWING, 200, 0)); // Give glow effect to hit entity for 10 seconds (200 ticks)
    }
    arrow.remove(); // remove the arrow stuck in the ground
}
```

### onHitEntity
Called when an entity is hit by this arrow.

```java
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;

...

// Example
public void onHitEntity(Player shooter, Arrow arrow, Entity entity) { // give hit entity glow effect for 10 seconds
    if (!(entity instanceof LivingEntity)) { // check if entity is a living entity
        return;
    }
    LivingEntity livingEntity = (LivingEntity) entity; // cast it to the living entity type
    livingEntity.addPotionEffect(new PotionEffect(PotionEffectType.GLOWING, 200, 0)); // Give glow effect to hit entity for 10 seconds (200 ticks)
}
```

### ModifyDamage
Modify the final damage of the arrow. `damage` is the current final damage. Returning `-1` means not affecting the final damage.

In the case of bow with multiple slots, the first arrow returning a non-`-1` values will determine the final damage, so don't use `return damage;` if this arrow won't affect the final damage. Instead, use `return -1`.

```java
// Example
public double ModifyDamage(Player shooter, Arrow arrow, LivingEntity entity, double damage) { // deals true damage
    entity.setHealth(entity.getHealth() - damage); // true damage
    return 0; // the damage is dealt by setHealth, so set the arrow damage to 0
}
```

### GetLore
Add item lore to the custom arrow item
```java
// Example
public ArrayList<String> getLore() {
    ArrayList<String> lore = new ArrayList<String>();
    lore.add("line 1");
    lore.add("line 2");
    lore.add("line 3");
    return lore;
}
```

## Register the Arrow
Add this line in the `register()` function of the `ArrowRegistry` class in `src/main/java/dev/covector/arrow/ArrowRegistry.java`
```java
arrowTypes.add(new ExampleArrow());
```

## Inheriting `PierceAwareArrow` Instead of `CustomArrow`
By default, `onHitEntity` handles each pierced entity independently.

However, there are cases where the behavior is determined by other hit entity (e.g. Having the power of the ability scaled to the hit entity count).

This is where `PierceAwareArrow` becomes useful. It centralizes the `onHitEntity` logic into one method `onAfterHitAll`, which runs after either 1.) the arrow hits the ground or 2.) the arrow reaches its piercing limit.

`LifeStealArrow` and `SwapArrow` inherit from this class.

Example framework:
```java
package dev.covector.customarrows.arrow;

import org.bukkit.Color;
import org.bukkit.entity.Arrow;
import org.bukkit.entity.Entity;
import org.bukkit.entity.LivingEntity;
import org.bukkit.entity.Player;
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;

import java.util.ArrayList;

public class PierceAwareExampleArrow extends PierceAwareArrow {
    private static Color color = Color.BLACK;
    private static String name = "Pierce Aware Example Arrow";

    public void onAfterHitAll(Player shooter, Arrow arrow, Entity[] entities) {
        int livingEntityCount = 0;
        for (int i = 0; i < entities.length; i++) {  // count the number of living entity hit
            if (entities[i] instanceof LivingEntity) {
                livingEntityCount++;
            }
        }
        for (int i = 0; i < entities.length; i++) {  // give all the hit entities glowing effect with `hit count` seconds
            if (entities[i] instanceof LivingEntity) {
                LivingEntity livingEntity = (LivingEntity) entity;
                livingEntity.addPotionEffect(new PotionEffect(PotionEffectType.GLOWING, 20 * livingEntityCount , 0));
            }
        }
    }

    public Color getColor() {
        return color;
    }

    public double ModifyDamage(Player shooter, Arrow arrow, LivingEntity entity, double damage) {
        return -1;
    }

    public String getName() {
        return name;
    }

    public ArrayList<String> getLore() {
        ArrayList<String> lore = new ArrayList<String>();
        return lore;
    }
}
```

You can, but is not required to, override the `onHitGround` and `onHitEntity` methods. However, you have to call the super method.
```java
// Example
public void onHitGround(Player shooter, Arrow arrow, Location location, BlockFace blockFace) {
    // do something

    ...

    super.onHitGround(shooter, arrow, location, blockFace);
}

public void onHitEntity(Player shooter, Arrow arrow, Entity entity) {
    // do something

    ...

    super.onHitEntity(shooter, arrow, entity);
}
```