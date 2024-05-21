This page shows a list of events and the requirement of each effect.
# Effects
## ACTION_BAR
- This effect applies an action bar to the player.
- The keys required are:
  *  `Text:` which requires a `String` in order for it to be applied.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - ACTION_BAR:
        - Text: "&bThis is some text"
```

## BURN
- This effect puts/removes fire on the player
- The keys required are:
  - `Action-Type:` where you can have `add` or `remove`
- The keys that are optional are:
  - `Time:` how long a burn will be applied for in seconds (20 ticks * seconds). Defaults to 5 seconds if the key is missing.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - BURN:
        - Action-Type: Add
          Time: 5

  - <Event-Name>:
      Effects:
      - BURN:
        - Action-Type: Remove
```

## CANCEL_EVENT
- Cancels a cancellable event.
- The keys required are:
  *  `Boolean:` which requires a `boolean (true/false)` in order for it to be applied.

> [!IMPORTANT]
> Only certain events can be cancelled. Here is a list of events that can be cancelled.

Cancellable Events:
- ATTACK
- CONSUME
- DAMAGED
- PLAYER_ELYTRA_BOOST
- HOOK
- JUMP
- ON_POTION_EFFECT

```yaml
Events:
  - <Event-Name>:
      Effects:
      - CANCEL_EVENT:
        - Boolean: true
```

## EXP_LEVEL
- This effect adds/removes experience levels to the player.
- The keys required are:
  *  `Amount:` which requires a `Integer` in order for it to be applied. The value cannot be 0.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - EXP_LEVEL:
        - Amount: 5 # Adds 5 levels
  - <Event-Name>:
      Effects:
      - EXP_LEVEL:
        - Amount: -5 # Removes 5 levels
```

## HEALTH
- This effect adds/removes health to the player.
- The keys required are:
  *  `Amount:` which requires a `Double` in order for it to be applied. The value cannot be 0.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - HEALTH:
        - Amount: 5.0 # Adds 5 health / 2.5 hearts
  - <Event-Name>:
      Effects:
      - HEALTH:
        - Amount: -5.0 # Removes 5 health / 2.5 hearts
```

## HUNGER
- This effect adds/removes health to the player.
- The keys required are:
  *  `Amount:` which requires a `Integer` in order for it to be applied. The value cannot be 0.
> [!NOTE]
> There is no ceiling on the food level, meaning that a player can gain a food level that doesn't appear in game (10 food levels shown in game).

```yaml
Events:
  - <Event-Name>:
      Effects:
      - HUNGER:
        - Amount: 5.0 # Adds 5 hunger bars 
  - <Event-Name>:
      Effects:
      - HUNGER:
        - Amount: -5.0 # Removes 5 hunger bars
```

## PARTICLE
- This effect spawns a particle at the player.
- The keys required are:
  *  `Particle:` which requires a [Particle Type](https://jd.papermc.io/paper/1.20.6/org/bukkit/Particle.html) in order for it to be applied.
  *  `Count:` which requires an `Integer` in order for it to be applied. This represents the amount of particles spawned.
  *  `Offset:` which requires a `Double` in order for it to be applied. This represents the offset of the particle.
> [!NOTE]
> Each particle may have a data field. This data field is different for each particle and this can be found [here](https://jd.papermc.io/paper/1.20.6/org/bukkit/Particle.html).
- The keys that are optional are:
  - `Data:` represents a map of data for the certain particle.
    - `MaterialData as datatype` is represented by `Material:` which represents a certain [Material](https://jd.papermc.io/paper/1.20.6/org/bukkit/material/package-summary.html).
    - `BlockData as datatype` is represented by `Material:` which represents a certain [Material](https://jd.papermc.io/paper/1.20.6/org/bukkit/material/package-summary.html).
    - `Integer as datatype` is represented by `Int:`
    - `Float as datatype` is represented by `Float:`
    - `Vibration as datatype` is represented by `Arrival-Time:` which is an `Integer`. This represents the arrival time of the vibration represented in ticks.
    - `Particle.DustTransition as datatype` is represented by `From-Hex:`, `To-Hex:` and `Size:` which is a `String`, `String`, and `Float` respectively. The hex code must be formatted as `#fcba03`.
    - `Particle.DustOptions as datatype` is represented by `Hex-Color:` and `Size:` which is a `String` and `Float` respectively. The hex code must be formatted as `#fcba03`.
    - `ItemStack as datatype` is represented by `Material:` which represents a certain [Material](https://jd.papermc.io/paper/1.20.6/org/bukkit/material/package-summary.html).

```yaml
Events:
  - <Event-Name>:
      Effects:
        - PARTICLE:
          - Particle: REDSTONE
            Count: 20
            Offset: 1.0
            Data:
              Hex-Color: "#fcba03"
              Size: 5.0
```

## PLAY_SOUND
- This effect plays a certain sound to the player
- The keys required are:
  * `Sound:` which requires a [Sound Type](https://jd.papermc.io/paper/1.20.6/org/bukkit/Sound.html) in order for it to be applied. This value cannot be empty
  * `Volume:` which requires a float. Must be greater than 0.
  * `Pitch:` which requires a float. Must be greater than 0.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - PLAY_SOUND:
        - Sound: ENTITY_ENDERMAN_TELEPORT
          Volume: 1.5
          Pitch: 1.0
```
```

## POTION
- This effect adds a potion effect to the player.
- The keys required are:
  * `Action-Type:` where you can have `add` or `remove`.
  * `Type:` which requires a [Potion Effect Type](https://jd.papermc.io/paper/1.20.6/org/bukkit/potion/PotionEffectType.html) in order for it to be applied. The value cannot be empty.
  * `Duration:` which requires an `Integer` and represented in seconds (seconds * 20 ticks is the overall duration).
  * `Amplifier:` which requires an `Integer`. This represents what level the potion effect is.
  * `Ambient:` which requires an `Boolean (true/false). This makes potion effect produce more, translucent, particles.
  * `Particles:` which requires an `Boolean (true/false). This shows potion effect particles.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - PERM_POTION:
          - Type: HEALTH_BOOST
            Amplifier: 0
            Ambient: false
            Particles: false
```

## PERM_POTION
- This effect adds a permanent potion effect to the player.
- The keys required are:
  * `Type:` which requires a [Potion Effect Type](https://jd.papermc.io/paper/1.20.6/org/bukkit/potion/PotionEffectType.html) in order for it to be applied. The value cannot be empty.
  * `Amplifier:` which requires an `Integer`. This represents what level the potion effect is.
  * `Ambient:` which requires an `Boolean (true/false). This makes potion effect produce more, translucent, particles.
  * `Particles:` which requires an `Boolean (true/false). This shows potion effect particles.

> [!Note]
> If you do not have the armor set equipped and fire the event again, the permanent effect will be removed.

```yaml
Events:
  - <Event-Name>:
      Effects:
      - PERM_POTION:
          - Type: HEALTH_BOOST
            Amplifier: 0
            Ambient: false
            Particles: false
```